# Lab05S01 — Especificação Arquitetural e Padrões de Projeto (Release 3)

**Sistema:** Sistema de Moeda Estudantil  
**Disciplina:** Laboratório de Desenvolvimento de Software — PUC Minas  
**Sprint:** Lab05S01 (Release 3 — Evolução com Padrões de Projeto GoF e GRASP)  
**Enunciado:** [`docs/enunciado_lab05.pdf`](enunciado_lab05.pdf)

---

## 1. Funcionalidades Selecionadas

Para a evolução da Release 3 do Sistema de Moeda Estudantil, foram selecionadas duas funcionalidades complementares que atuam diretamente sobre o núcleo de troca de moedas por vantagens, aproveitando os atores já existentes na aplicação (**Aluno**, **Empresa Parceira** e **Sistema**):

| # | Seção do Enunciado | Funcionalidade | Padrão GoF Principal | Principais Padrões GRASP |
|---|---|---|---|---|
| **1** | **2.3** | Controle do ciclo de vida dos resgates | **State** | Information Expert, Polymorphism, Protected Variations, Controller, High Cohesion, Low Coupling, Pure Fabrication |
| **2** | **2.4** | Emissão de cupons e comprovantes de resgate | **Factory Method** | Creator, Polymorphism, Pure Fabrication, Protected Variations, Indirection, High Cohesion, Low Coupling |

A escolha conjunta de **2.3** e **2.4** garante coesão arquitetural: na Release 2, `AlunoService.resgatarVantagem` criava uma `Transacao` estática do tipo `RESGATE`, gerava um código genérico (`MOE-XXXXXXXX`) e disparava e-mails com texto fixo em `EmailService`. Com a evolução proposta, o resgate passa a ter ciclo de vida governado pelo padrão **State** e, ao transitar para o estado de aguardando utilização, delega a emissão do documento específico da categoria da vantagem ao padrão **Factory Method**.

---

## 2. Funcionalidade 1: Controle do Ciclo de Vida dos Resgates (Seção 2.3)

### 2.1 Problema de Projeto Identificado

Na implementação atual (Release 2), o resgate de uma vantagem é tratado como um evento instantâneo e irreversível:

- `AlunoService.resgatarVantagem(Long idAluno, Long idVantagem)` debita o saldo do aluno, gera o código `MOE-XXXXXXXX` e grava apenas uma `Transacao` com `TipoTransacao.RESGATE` (`backend/src/main/java/br/pucminas/moeda/model/Transacao.java`).
- Não existe controle de situação do resgate após a solicitação: o sistema não distingue um cupom ainda pendente de uso de um cupom já conferido presencialmente pela empresa parceira, cancelado com estorno ou expirado pelo término do prazo.
- Se as regras de transição entre os estados (**Solicitado**, **Aguardando utilização**, **Confirmado**, **Cancelado** e **Expirado**) fossem implementadas de forma procedural em `AlunoService` ou `EmpresaService`, o código acumularia extensas estruturas condicionais (`if/else` ou `switch`) repetidas em cada operação (`emitir`, `confirmar`, `cancelar`, `expirar`), dificultando manutenção, testes e evolução.
- Sem encapsulamento das regras de transição, o sistema fica vulnerável a transições inválidas de domínio — por exemplo, confirmar um resgate já expirado, cancelar um resgate já confirmado ou retornar um resgate confirmado para o estado solicitado.

**Desafio central:** organizar os comportamentos específicos de cada estágio e impor as regras válidas de transição do resgate sem concentrar múltiplas condições em estruturas condicionais extensas.

### 2.2 Responsabilidades Envolvidas

| Participante / Componente | Responsabilidades |
|---|---|
| **Aluno** | Solicitar o resgate de uma vantagem ativa; acompanhar o status do resgate no extrato; solicitar cancelamento enquanto o resgate estiver em estado elegível e dentro da validade. |
| **Empresa Parceira** | Conferir o código de resgate apresentado pelo aluno; confirmar a utilização do cupom; cancelar resgates pendentes quando aplicável pelas regras do parceiro. |
| **ResgateController** (ou endpoints de resgate em `AlunoController` e `EmpresaController`) | Receber requisições HTTP autenticadas (`AuthInterceptor`), validar titularidade (`AuthService.exigirDono`) e delegar ações ao serviço de domínio. |
| **ResgateService** | Orquestrar o caso de uso em fronteira transacional (`@Transactional`), carregar agregados (`Aluno`, `Vantagem`, `Resgate`), coordenar estorno financeiro (`Transacao`) e acionar notificações (`EmailService`). |
| **Resgate** (Contexto do padrão State) | Manter os dados do resgate (`status`, `codigoCupom`, `dataSolicitacao`, `dataValidade`, `dataConfirmacao`, `dataCancelamento`, `motivoCancelamento`) e delegar decisões de transição ao `EstadoResgate` correspondente ao seu estado atual. |
| **EstadoResgate e estados concretos** | Definir quais transições são permitidas em cada estado, executar efeitos colaterais de domínio permitidos e rejeitar transições inválidas lançando `RegraNegocioException` (HTTP 422). |
| **ResgateExpiracaoScheduler** | Executar rotina periódica para localizar resgates em `AGUARDANDO_UTILIZACAO` com `dataValidade < agora` e acionar a transição para `EXPIRADO`. |
| **EmailService** | Notificar aluno e empresa parceira nos eventos de emissão, cancelamento e expiração, sem desfazer transações em caso de falha SMTP. |

### 2.3 Padrão de Projeto GoF Escolhido e Justificativa Técnica

**Padrão GoF:** **State** (Comportamental).

#### Estrutura Proposta

- **Context (`Resgate`):** entidade JPA associada a `Aluno`, `Vantagem` e às `Transacao` financeiras (débito e eventual estorno). Armazena `StatusResgate status` no banco de dados e resolve a instância de `EstadoResgate` correspondente (via método `getEstadoAtual()` ou mapeamento imutável de instâncias sem estado/stateless).
- **State (`EstadoResgate`):** interface que declara as operações dependentes de estado:
  - `emitirCupom(Resgate resgate, ContextoTransicao ctx)`
  - `confirmar(Resgate resgate, String codigoInformado, ContextoTransicao ctx)`
  - `cancelar(Resgate resgate, String motivo, ContextoTransicao ctx)`
  - `expirar(Resgate resgate, ContextoTransicao ctx)`
- **Concrete States:**
  - `SolicitadoState`: permite transitar para `AGUARDANDO_UTILIZACAO` (após geração do documento) ou para `CANCELADO` (em caso de falha ou desistência antes do envio). Rejeita `confirmar()` e `expirar()`.
  - `AguardandoUtilizacaoState`: permite transitar para `CONFIRMADO` (código válido, empresa dona da vantagem e dentro do prazo), `CANCELADO` (dentro do prazo, acionando estorno de moedas ao aluno) ou `EXPIRADO` (quando `agora > dataValidade`). Rejeita nova emissão de cupom.
  - `ConfirmadoState`: estado terminal; rejeita todas as tentativas de transição (impede retorno para `SOLICITADO`, cancelamento posterior ou expiração).
  - `CanceladoState`: estado terminal; rejeita todas as tentativas de transição.
  - `ExpiradoState`: estado terminal; rejeita confirmação, cancelamento ou reabertura.

#### Justificativa Técnica

1. **Eliminação de condicionais extensas:** cada estado concentra apenas as transições válidas para si, substituindo blocos `switch (resgate.getStatus())` espalhados pelos serviços.
2. **Invariantes explícitas e seguras:** regras como "um resgate confirmado nunca volta a solicitado" ficam garantidas estruturalmente pela implementação de `ConfirmadoState`, reduzindo a chance de regressões.
3. **Aderência ao Princípio Aberto/Fechado (OCP) e Responsabilidade Única (SRP):** adicionar um novo estado (por exemplo, `EM_CONTESTACAO`) requer criar uma nova classe implementando `EstadoResgate` e ajustar apenas as transições que levam a ele, sem reescrever toda a lógica dos demais estados.
4. **Compatibilidade com persistência JPA:** persistir o enum `StatusResgate` na entidade `Resgate` e mapear cada constante para sua implementação stateless de `EstadoResgate` evita acoplamento do Hibernate a hierarquias polimórficas desnecessárias no banco relacional.

### 2.4 Padrões GRASP Aplicados e Justificativa

| Padrão GRASP | Onde é Aplicado | Justificativa Técnica |
|---|---|---|
| **Information Expert** | `Resgate` e `Aluno` | `Resgate` detém seu estado atual, código de conferência e prazo de validade; `Aluno` detém seu saldo (`debitar`/`creditar`). Cada objeto executa verificações e mutações sobre os dados dos quais é especialista. |
| **Polymorphism** | `EstadoResgate` e suas 5 implementações concretas | O comportamento variável por estado é resolvido por despacho polimórfico (`estadoAtual.confirmar(...)`, `estadoAtual.cancelar(...)`), removendo ramificações explícitas por tipo/status. |
| **Protected Variations** | Interface `EstadoResgate` | Protege `Resgate` e `ResgateService` contra variações nas regras de transição ou inclusão de novos estados no ciclo de vida. |
| **Controller** | `ResgateController` / `AlunoController` / `EmpresaController` | Recebem os eventos externos do sistema (solicitar, confirmar, cancelar), validam autenticação/autorização e delegam a execução ao `ResgateService`, mantendo a camada HTTP fina. |
| **High Cohesion** | `SolicitadoState`, `AguardandoUtilizacaoState`, `ConfirmadoState`, `CanceladoState`, `ExpiradoState` | Cada classe tem responsabilidade bem delimitada às regras de um único estado do ciclo de vida, evitando serviços monolíticos. |
| **Low Coupling** | `ResgateService` interagindo com `Resgate` via `EstadoResgate` | O serviço não depende de classes concretas de estado nem de regras internas de cada transição, facilitando testes unitários isolados de cada estado. |
| **Pure Fabrication** | `ResgateExpiracaoScheduler` | A verificação periódica de cupons vencidos não pertence naturalmente a `Aluno`, `EmpresaParceira` ou `Resgate`; o agendador (análogo ao `SemestreScheduler` existente) encapsula essa responsabilidade técnica. |

### 2.5 Integração com a Arquitetura Existente

A evolução mantém intacta a arquitetura MVC em camadas do projeto (`controller` -> `service` -> `repository` -> `model`), utilizando Spring Boot 3.4, JPA (H2/PostgreSQL) e React 19:

- **Camada `model` (`br.pucminas.moeda.model`):**
  - Nova entidade `Resgate` com relacionamento `@ManyToOne` para `Aluno` e `Vantagem`, `@OneToOne` para a `Transacao` de débito (`RESGATE`) e opcionalmente para a `Transacao` compensatória (`ESTORNO_RESGATE`), além de `StatusResgate status`, `String codigoCupom`, `LocalDateTime dataSolicitacao`, `LocalDateTime dataValidade`, `LocalDateTime dataConfirmacao`, `LocalDateTime dataCancelamento` e `String motivoCancelamento`.
  - Novo valor `ESTORNO_RESGATE` em `TipoTransacao` para preservar o histórico imutável do extrato quando um resgate é cancelado (sem apagar a transação original).
  - Novo subpacote `br.pucminas.moeda.model.estado` contendo `StatusResgate`, `EstadoResgate` e as 5 classes concretas de estado.
- **Camada `repository` (`br.pucminas.moeda.repository`):**
  - Novo `ResgateRepository` com consultas por aluno, por empresa da vantagem, por código de cupom e `findByStatusAndDataValidadeBefore(StatusResgate.AGUARDANDO_UTILIZACAO, LocalDateTime.now())` para o job de expiração.
- **Camada `service` (`br.pucminas.moeda.service`):**
  - Novo `ResgateService` responsável por `solicitar`, `confirmar`, `cancelar` e `expirarVencidos`.
  - `AlunoService.resgatarVantagem(Long idAluno, Long idVantagem)` passa a delegar para `ResgateService.solicitar(idAluno, idVantagem)`, preservando compatibilidade com a rota existente.
  - `ExtratoService` passa a incluir o status atual do resgate e a data de validade no `TransacaoResponseDTO` (ou em `ResgateResponseDTO`).
- **Camada `controller` (`br.pucminas.moeda.controller`):**
  - Mantém `POST /api/alunos/{id}/resgatar-vantagem/{idVantagem}`.
  - Adiciona `PATCH /api/alunos/{id}/resgates/{idResgate}/cancelar` (protegido por `AuthService.exigirDono(usuario, Aluno.class, id)`).
  - Adiciona `PATCH /api/empresas/{id}/resgates/{idResgate}/confirmar` e `PATCH /api/empresas/{id}/resgates/{idResgate}/cancelar` (protegidos por `AuthService.exigirDono(usuario, EmpresaParceira.class, id)` e verificação de que a vantagem pertence à empresa).
- **Camada `config` (`br.pucminas.moeda.config`):**
  - Novo `ResgateExpiracaoScheduler` usando `@Scheduled` (mesmo padrão do `SemestreScheduler`), executando periodicamente a expiração de resgates vencidos.
- **Frontend (`frontend/src/pages/`):**
  - `AlunoHome.jsx` e `Extrato.jsx`: exibição de badge de status (`Aguardando utilização`, `Confirmado`, `Cancelado`, `Expirado`), data de validade e botão **Cancelar resgate** quando em `AGUARDANDO_UTILIZACAO`.
  - `EmpresaHome.jsx` (aba *Resgates*): ação **Confirmar cupom** (com validação do código apresentado pelo aluno) e **Cancelar**, habilitadas apenas para resgates em `AGUARDANDO_UTILIZACAO`.

### 2.6 Resumo de Estados e Transições do Objeto `Resgate`

| Estado de Origem | Evento | Condição (Guarda) | Ações na Transição | Estado de Destino |
|---|---|---|---|---|
| `[*]` | `solicitarResgate()` | Vantagem ativa **e** `aluno.saldo >= vantagem.custo` | Debitar saldo do aluno; criar `Transacao(RESGATE)`; persistir `Resgate` | `Solicitado` |
| `Solicitado` | `emitirCupom()` | Documento gerado com sucesso pelo Factory Method | Gerar código `MOE-XXXXXXXX`; definir `dataValidade`; persistir documento; enviar e-mails | `AguardandoUtilizacao` |
| `Solicitado` | `cancelar()` | Falha na emissão ou desistência antes do envio | Estornar moedas ao aluno; criar `Transacao(ESTORNO_RESGATE)` | `Cancelado` |
| `AguardandoUtilizacao` | `confirmar(codigo)` | Empresa dona da vantagem **e** código confere **e** `agora <= dataValidade` | Registrar `dataConfirmacao`; marcar documento como utilizado | `Confirmado` |
| `AguardandoUtilizacao` | `cancelar(motivo)` | Solicitado pelo aluno ou empresa dona **e** `agora <= dataValidade` | Invalidar documento; estornar moedas ao aluno; criar `Transacao(ESTORNO_RESGATE)`; notificar partes | `Cancelado` |
| `AguardandoUtilizacao` | `expirar()` | `agora > dataValidade` (acionado pelo scheduler ou checagem na tentativa de uso) | Invalidar documento por vencimento; notificar aluno | `Expirado` |
| `Confirmado` / `Cancelado` / `Expirado` | Qualquer transição | — | Lançar `RegraNegocioException` (HTTP 422 — transição não permitida) | Sem mudança |

### 2.7 Diagramas da Funcionalidade 1

- **Diagrama de Estados (`Resgate`):** [`docs/diagramas/lab05/diagrama_estados_resgate.svg`](diagramas/lab05/diagrama_estados_resgate.svg) (fonte: [`diagrama_estados_resgate.puml`](diagramas/lab05/diagrama_estados_resgate.puml))
- **Diagrama de Visão Geral (Fluxo de Execução):** [`docs/diagramas/lab05/diagrama_visao_geral_ciclo_resgates.svg`](diagramas/lab05/diagrama_visao_geral_ciclo_resgates.svg) (fonte: [`diagrama_visao_geral_ciclo_resgates.puml`](diagramas/lab05/diagrama_visao_geral_ciclo_resgates.puml))

---

## 3. Funcionalidade 2: Emissão de Cupons e Comprovantes de Resgate (Seção 2.4)

### 3.1 Problema de Projeto Identificado

Na implementação atual (Release 2), todas as vantagens resgatadas produzem exatamente o mesmo formato de cupom, independentemente de sua natureza:

- `Vantagem` (`backend/src/main/java/br/pucminas/moeda/model/Vantagem.java`) possui apenas `nome`, `descricao`, `foto`, `custo` e `empresa`, sem classificação por categoria (restaurante, mensalidade ou produto).
- `AlunoService.geraCodigoCupom()` gera somente uma string `MOE-XXXXXXXX`, e `EmailService.enviarEmailCupomAluno` / `enviarEmailNotificacaoEmpresa` montam mensagens genéricas fixas para "troca presencial".
- Porém, conforme o domínio do sistema, cada categoria exige um documento com estrutura e dados próprios:
  - **Desconto em restaurantes:** cupom contendo código de resgate, percentual ou valor do desconto e orientações de uso no estabelecimento.
  - **Desconto em mensalidade:** comprovante contendo código de resgate, valor do benefício e identificação completa do aluno (nome, CPF, curso e instituição) para conferência financeira.
  - **Aquisição de produtos:** voucher contendo código de resgate, identificação do produto e instruções/prazo de retirada junto à empresa parceira.
- Embora distintos em conteúdo e regras de formatação, todos os documentos compartilham operações comuns: geração do código de resgate, vínculo com o identificador do resgate, controle de validade e disponibilização para envio por e-mail.
- Concentrar a criação de todos os tipos em `AlunoService` ou `EmailService` com condicionais `if/else` por categoria violaria os princípios de responsabilidade única e aberto/fechado, aumentando o acoplamento a cada nova categoria adicionada.

**Desafio central:** permitir a instanciação e emissão de diferentes tipos de cupons e comprovantes conforme a categoria da vantagem, compartilhando o fluxo comum sem concentrar lógica condicional extensa em uma única classe.

### 3.2 Responsabilidades Envolvidas

| Participante / Componente | Responsabilidades |
|---|---|
| **Empresa Parceira** | Selecionar a `CategoriaVantagem` (`RESTAURANTE`, `MENSALIDADE` ou `PRODUTO`) e informar os detalhes específicos (ex.: percentual de desconto ou instruções de retirada) ao cadastrar a vantagem; receber e conferir o documento emitido no resgate. |
| **Aluno** | Resgatar a vantagem desejada; receber por e-mail (e consultar no sistema) o cupom, comprovante ou voucher específico da categoria resgatada. |
| **ResgateService** | Identificar a categoria da vantagem resgatada, obter o criador adequado via registro desacoplado e coordenar a persistência do documento e o disparo de e-mail. |
| **DocumentoResgateRegistry** | Mapear cada `CategoriaVantagem` para seu `DocumentoResgateCreator` correspondente (injetado automaticamente pelo Spring), evitando `switch`/`if-else` centralizado. |
| **DocumentoResgateCreator** (Criador abstrato — Factory Method) | Implementar o fluxo comum de emissão (`emitirDocumento`: geração de código `MOE-XXXXXXXX`, data de emissão, data de validade e associação ao resgate) e declarar o método fábrica abstrato `criarDocumento(Resgate resgate, String codigo, LocalDateTime validade)`. |
| **Criadores Concretos** (`CupomRestauranteCreator`, `ComprovanteMensalidadeCreator`, `VoucherProdutoCreator`) | Instanciar o documento concreto adequado à categoria, preenchendo os atributos específicos extraídos de `Resgate`, `Vantagem` e `Aluno`. |
| **DocumentoResgate e Produtos Concretos** (`CupomRestaurante`, `ComprovanteMensalidade`, `VoucherProduto`) | Representar o documento emitido e fornecer polimorficamente assunto, resumo e corpos formatados para os e-mails do aluno e da empresa parceira. |
| **EmailService** | Consumir a abstração `DocumentoResgate` para enviar os e-mails ao aluno e à empresa parceira (ou registrar log simulado quando `MAIL_HOST` não está configurado), sem conhecer as subclasses concretas de documento. |

### 3.3 Padrão de Projeto GoF Escolhido e Justificativa Técnica

**Padrão GoF:** **Factory Method** (Criacional).

#### Estrutura Proposta

- **Product (`DocumentoResgate`):** interface ou classe abstrata base com atributos e operações comuns:
  - `getCodigoResgate()` (`MOE-XXXXXXXX`)
  - `getIdResgate()`
  - `getTipoDocumento()` (`CUPOM_RESTAURANTE`, `COMPROVANTE_MENSALIDADE`, `VOUCHER_PRODUTO`)
  - `getDataEmissao()` e `getDataValidade()`
  - `getAssuntoEmailAluno()` / `gerarCorpoEmailAluno()`
  - `getAssuntoEmailEmpresa()` / `gerarCorpoEmailEmpresa()`
  - `gerarResumoDetalhado()` (para exibição na API/frontend)
- **Concrete Products:**
  - `CupomRestaurante`: inclui percentual ou valor do desconto, nome/CNPJ do restaurante e regras de apresentação no estabelecimento.
  - `ComprovanteMensalidade`: inclui valor do benefício e identificação completa do aluno (`nome`, `cpf`, `curso`, `instituicao`), pronto para protocolo na secretaria/financeiro.
  - `VoucherProduto`: inclui identificação/descrição do produto, empresa parceira e orientações/prazo para retirada presencial.
- **Creator (`DocumentoResgateCreator`):** classe abstrata que define:
  - `getCategoriaSuportada()`: retorna a `CategoriaVantagem` atendida pelo criador.
  - `emitirDocumento(Resgate resgate, LocalDateTime validade)`: executa a lógica comum (geração do código `MOE-XXXXXXXX`, captura de metadados comuns do resgate e invocação do método fábrica).
  - `protected abstract DocumentoResgate criarDocumento(Resgate resgate, String codigo, LocalDateTime validade)`: o **Factory Method** propriamente dito.
- **Concrete Creators:**
  - `CupomRestauranteCreator` (atende `CategoriaVantagem.RESTAURANTE`)
  - `ComprovanteMensalidadeCreator` (atende `CategoriaVantagem.MENSALIDADE`)
  - `VoucherProdutoCreator` (atende `CategoriaVantagem.PRODUTO`)
- **Despacho sem condicionais (`DocumentoResgateRegistry`):** componente Spring que recebe `List<DocumentoResgateCreator>` por injeção de dependência e indexa cada criador em um `Map<CategoriaVantagem, DocumentoResgateCreator>`. Ao adicionar uma nova categoria, basta registrar um novo `@Component` que estenda `DocumentoResgateCreator`.

#### Justificativa Técnica

1. **Desacoplamento da instanciação:** `ResgateService` e `EmailService` dependem apenas das abstrações `DocumentoResgateCreator` e `DocumentoResgate`, sem nunca chamar `new CupomRestaurante(...)` ou `new VoucherProduto(...)`.
2. **Reaproveitamento do comportamento comum:** o criador abstrato centraliza a geração do código `MOE-XXXXXXXX`, o vínculo com o resgate e a definição de validade, evitando duplicação entre os tipos de documento.
3. **Extensibilidade sem modificação (OCP):** novas categorias de vantagem (ex.: *Desconto em Eventos* ou *Vale-Livro*) exigem apenas uma nova dupla *Produto Concreto + Criador Concreto* marcada como `@Component`, sem alterar `ResgateService`, `EmailService` ou estruturas `switch`.
4. **Por que Factory Method em vez de Simple Factory ou Abstract Factory?**
   - Uma *Simple Factory* concentraria um `switch` central com toda a lógica de instanciação em uma única classe — exatamente o antipadrão que o enunciado pede para evitar.
   - *Abstract Factory* seria indicado se o sistema precisasse criar famílias correlatas de múltiplos produtos distintos por categoria (ex.: documento + validador + notificador específicos que precisam combinar entre si); aqui há uma única hierarquia de produto (`DocumentoResgate`) acoplada a um fluxo comum de emissão, tornando o **Factory Method** a escolha mais enxuta e precisa.

### 3.4 Padrões GRASP Aplicados e Justificativa

| Padrão GRASP | Onde é Aplicado | Justificativa Técnica |
|---|---|---|
| **Creator** | `CupomRestauranteCreator`, `ComprovanteMensalidadeCreator`, `VoucherProdutoCreator` | Cada criador concreto possui o conhecimento específico dos campos e regras exigidos pelo seu tipo de documento, sendo o candidato natural para instanciá-lo. |
| **Polymorphism** | `DocumentoResgate` consumido por `EmailService` e `ResgateService` | A formatação dos e-mails e do resumo exibido ao usuário varia por tipo de documento via polimorfismo (`documento.gerarCorpoEmailAluno()`), eliminando condicionais por categoria. |
| **Pure Fabrication** | `DocumentoResgateCreator` e `DocumentoResgateRegistry` | Não são entidades do domínio de negócio original, mas abstrações criadas para manter alta coesão e evitar que `Vantagem`, `AlunoService` ou `EmailService` assumam a lógica de criação e despacho de documentos. |
| **Protected Variations** | Interfaces `DocumentoResgate` e `DocumentoResgateCreator` | Isolam os pontos de variação (novas categorias de vantagem e novos formatos de comprovante) para que mudanças neles não se propaguem pelo núcleo do sistema. |
| **Indirection** | `DocumentoResgateRegistry` entre `ResgateService` e os criadores concretos | Introduz um ponto intermediário de resolução por categoria, removendo o acoplamento direto entre o caso de uso de resgate e as classes concretas de criação. |
| **High Cohesion** | Cada produto concreto (`CupomRestaurante`, `ComprovanteMensalidade`, `VoucherProduto`) | Cada classe concentra apenas os dados e a apresentação do seu respectivo documento, mantendo o código enxuto e legível. |
| **Low Coupling** | `EmailService` dependendo apenas de `DocumentoResgate` | `EmailService` fica restrito ao transporte SMTP/log simulado, sem depender dos detalhes internos de cada categoria de vantagem. |

### 3.5 Integração com a Arquitetura Existente

A funcionalidade integra-se diretamente às camadas existentes do projeto:

- **Camada `model` (`br.pucminas.moeda.model`):**
  - Novo enum `CategoriaVantagem` (`RESTAURANTE`, `MENSALIDADE`, `PRODUTO`).
  - Evolução da entidade `Vantagem` adicionando `@Enumerated(EnumType.STRING) private CategoriaVantagem categoria` e metadados opcionais por categoria (`percentualDesconto`, `instrucoesUso`), mantendo compatibilidade com vantagens já cadastradas.
  - Novo subpacote `br.pucminas.moeda.model.documento` contendo `DocumentoResgate`, `TipoDocumentoResgate`, `StatusDocumento`, `CupomRestaurante`, `ComprovanteMensalidade`, `VoucherProduto`, `DocumentoResgateCreator` e os três criadores concretos.
  - Persistência dos metadados do documento emitido (tipo, código, resumo/conteúdo gerado, status de envio e data de validade) na entidade `DocumentoEmitido` associada `@OneToOne` ao `Resgate`, permitindo consulta posterior pelo aluno e pela empresa, além de reenvio em caso de falha SMTP.
- **Camada `service` (`br.pucminas.moeda.service`):**
  - `VantagemService.cadastrar(Long empresaId, VantagemRequest req)` passa a persistir `categoria` e os dados complementares da vantagem.
  - `DocumentoResgateRegistry` (em `service` ou `model.documento`) resolve o `DocumentoResgateCreator` adequado a partir de `vantagem.getCategoria()`.
  - `EmailService` ganha o método `enviarDocumentoResgate(Resgate resgate, DocumentoResgate documento)` que delega a montagem do assunto e corpo ao próprio `DocumentoResgate`, mantendo a decisão arquitetural da Release 2 (falha de SMTP registra erro no log e marca o documento como `FALHA_ENVIO` para reenvio, sem reverter o débito de moedas).
- **Camada `controller` e `dto` (`br.pucminas.moeda.controller`, `dto`):**
  - `VantagemRequest` e `VantagemResponse` incluem `categoria` (e campos opcionais como `percentualDesconto` / `instrucoesUso`).
  - Novo endpoint `GET /api/resgates/{idResgate}/documento` para consulta do cupom/comprovante/voucher emitido (acessível apenas ao aluno titular ou à empresa parceira da vantagem).
  - Novo endpoint opcional `POST /api/resgates/{idResgate}/documento/reenviar` para reenvio caso o documento esteja em `FALHA_ENVIO`.
- **Camada `config` (`br.pucminas.moeda.config`):**
  - `DataSeeder` atualizado para classificar as vantagens pré-cadastradas: *"Almoço com 20% de desconto"* e *"Café grátis"* como `RESTAURANTE`, *"Caderno universitário"* como `PRODUTO`, podendo incluir uma vantagem de `MENSALIDADE` para demonstração completa das três fábricas.
- **Frontend (`frontend/src/pages/`):**
  - `EmpresaHome.jsx`: seletor de **Categoria** no formulário *Nova vantagem* e campos contextuais (ex.: percentual de desconto para restaurante, instruções de retirada para produto).
  - `AlunoHome.jsx` e `Extrato.jsx`: exibição da categoria na vitrine e visualização do documento emitido (cupom, comprovante ou voucher) no histórico de resgates.

### 3.6 Resumo de Estados e Transições do Objeto `DocumentoResgate`

| Estado de Origem | Evento | Condição (Guarda) | Ações na Transição | Estado de Destino |
|---|---|---|---|---|
| `[*]` | `iniciarEmissao(resgate)` | Resgate criado em `SOLICITADO` | Identificar `CategoriaVantagem` e localizar `DocumentoResgateCreator` | `EmCriacao` |
| `EmCriacao` | `instanciarPorCategoria()` | Categoria suportada no `DocumentoResgateRegistry` | Invocar Factory Method concreto; gerar código `MOE-XXXXXXXX`; definir validade e campos específicos | `Gerado` |
| `Gerado` | `disponibilizarEmail()` | Envio SMTP bem-sucedido **ou** modo simulado (`MAIL_HOST` vazio) | Enviar/logar e-mail ao aluno e à empresa usando texto polimórfico | `Enviado` |
| `Gerado` | `disponibilizarEmail()` | SMTP configurado **e** falha no envio | Registrar erro no log sem desfazer a transação de moedas | `FalhaEnvio` |
| `FalhaEnvio` | `reenviarEmail()` | Envio bem-sucedido **e** `agora <= dataValidade` | Reenviar e-mails ao aluno e à empresa | `Enviado` |
| `FalhaEnvio` | `cancelarResgate()` | Resgate cancelado antes do reenvio | Revogar código do documento | `Invalidado` |
| `FalhaEnvio` | `expirarPrazo()` | `agora > dataValidade` | Encerrar validade do documento | `Expirado` |
| `Enviado` | `validarCodigo(codigo)` | Empresa confere código válido **e** `agora <= dataValidade` | Registrar baixa/utilização presencial | `Utilizado` |
| `Enviado` | `cancelarResgate()` | Resgate cancelado antes da utilização | Revogar código e notificar partes | `Invalidado` |
| `Enviado` | `expirarPrazo()` | `agora > dataValidade` | Encerrar validade do documento | `Expirado` |

### 3.7 Diagramas da Funcionalidade 2

- **Diagrama de Estados (`DocumentoResgate`):** [`docs/diagramas/lab05/diagrama_estados_documento_resgate.svg`](diagramas/lab05/diagrama_estados_documento_resgate.svg) (fonte: [`diagrama_estados_documento_resgate.puml`](diagramas/lab05/diagrama_estados_documento_resgate.puml))
- **Diagrama de Visão Geral (Fluxo de Execução):** [`docs/diagramas/lab05/diagrama_visao_geral_emissao_documentos.svg`](diagramas/lab05/diagrama_visao_geral_emissao_documentos.svg) (fonte: [`diagrama_visao_geral_emissao_documentos.puml`](diagramas/lab05/diagrama_visao_geral_emissao_documentos.puml))

---

## 4. Integração entre as Duas Funcionalidades

As duas funcionalidades cooperam em um único fluxo coeso dentro da arquitetura MVC do Sistema de Moeda Estudantil:

1. Quando o aluno aciona `POST /api/alunos/{id}/resgatar-vantagem/{idVantagem}`, o `ResgateService` cria o agregado `Resgate` no estado inicial `SOLICITADO` (**State**) após debitar o saldo do aluno e registrar `Transacao(RESGATE)`.
2. A transição `SolicitadoState -> AguardandoUtilizacaoState` invoca o `DocumentoResgateRegistry`, que resolve o `DocumentoResgateCreator` da categoria da vantagem (**Factory Method**) e emite o `DocumentoResgate` concreto (`CupomRestaurante`, `ComprovanteMensalidade` ou `VoucherProduto`).
3. O `DocumentoResgate` gerado é persistido junto ao `Resgate` e encaminhado ao `EmailService`, que obtém assunto e corpo polimorficamente.
4. A partir de `AGUARDANDO_UTILIZACAO`, qualquer evento posterior sobre o resgate (`confirmar`, `cancelar` ou `expirar`) é validado pelo `EstadoResgate` atual e reflete de forma consistente no estado do `DocumentoResgate` (`Utilizado`, `Invalidado` ou `Expirado`), garantindo integridade entre ciclo de vida, saldo do aluno e conferência pela empresa parceira.

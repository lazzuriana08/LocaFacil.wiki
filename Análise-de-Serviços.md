# Análise de Serviços — LocaFácil (Processo TO-BE: "Realizar Locação")

## 1. Objetivo do Documento

Este documento apresenta a análise de serviços baseada no processo **TO-BE** do sistema **LocaFácil**, com foco no processo de negócio **"Realizar Locação"**. O objetivo é **identificar operações candidatas (operações que o sistema deve executar)** a partir das tarefas e decisões do processo, **agrupá-las por entidade do domínio ou contexto lógico**, e **definir serviços** (classificados como **serviço de entidade**, **serviço de tarefa** e **serviço utilitário**) com base em boas práticas de coesão, baixo acoplamento e nomenclatura consistente, conforme os princípios de **Engenharia de Software Baseada em Componentes (ESBC)**.

---

## 2. Definição de Serviços Candidatos

### 2.1 Identificação de Operações Candidatas

Com base no diagrama BPMN do processo TO-BE ("Realizar Locação"), foram identificadas as seguintes operações que o sistema deverá executar:

| ID | TO - BE (tarefa/decisão no BPMN) | Operação (Sistema) | Descrição |
|---|---|---|---|
| OP-01 | **Usuário seleciona o produto para locação** | consultarProduto() | Sistema consulta e retorna os dados do produto escolhido |
| OP-02 | **Usuário informa o prazo/período da locação** | validarPrazoLocacao() | Sistema valida regras do prazo solicitado para locação |
| OP-03 | **Sistema verifica disponibilidade do produto no período** | verificarDisponibilidadeProduto() | Sistema valida se o produto está disponível no período informado |
| OP-04 | **Sistema inicia/solicita abertura da locação** | iniciarLocacao() | Sistema inicia uma locação (rascunho) com dados mínimos e regras aplicadas |
| OP-05 | **Sistema identifica o tipo/categoria do produto** | obterTipoProduto() | Sistema identifica o tipo/categoria do produto (ex.: Automóvel, Eletrônico) |
| OP-06 | **Sistema apresenta opções de seguro (quando aplicável)** | listarSegurosDisponiveis() | Sistema lista opções de seguro aplicáveis ao tipo de produto |
| OP-07 | **Sistema calcula valor do seguro no período** | calcularSeguroLocacao() | Sistema calcula prêmio total do seguro para o prazo da locação |
| OP-08 | **Usuário seleciona seguro e o sistema associa à locação** | vincularSeguroNaLocacao() | Sistema associa seguro selecionado à locação |
| OP-09 | **Sistema registra/confirma solicitação de locação** | registrarLocacao() | Sistema persiste a locação com status inicial apropriado (ex.: "aguardando pagamento") |
| OP-10 | **Gateway: "Produto disponível?" → Não / Sistema informa indisponibilidade** | notificarIndisponibilidade() | Sistema notifica o usuário sobre indisponibilidade e orienta próximos passos |

> **Observação:** As operações foram extraídas a partir das tarefas do processo TO-BE, convertendo cada tarefa em uma **capacidade do sistema** (verbo + objeto). Quando a tarefa era "do usuário" (ex.: selecionar produto), a operação foi modelada como aquilo que o **sistema precisa fazer** ao receber a ação (ex.: consultar produto/registrar seleção/validar datas).

---

### 2.2 Serviços Candidatos Identificados

As operações candidatas foram agrupadas por entidade do domínio e contexto lógico, gerando os seguintes serviços:

#### Diagrama UML de Classes/Interfaces



**Legenda:**
- **ProdutoService** (Serviço de Entidade): gerencia operações sobre a entidade Produto
- **LocacaoService** (Serviço de Tarefa): orquestra o processo de locação
- **SeguroService** (Serviço de Entidade): gerencia operações sobre a entidade Seguro
- **NotificacaoService** (Serviço Utilitário): serviço transversal de notificações

---

### 2.3 Descrição de Serviços

Descreva cada serviço, indicando: objetivo, operações, para cada operação detalhe dados de entrada, dados de saída e o passo a passo do fluxo lógico.

---

#### **Serviço: ProdutoService**

**Objetivo:** Gerenciar operações relacionadas ao catálogo de produtos disponíveis para locação, incluindo consulta de dados, verificação de disponibilidade e identificação de tipo/categoria.

---

##### **Operação: consultarProduto()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `idProduto: String` |
| **Dados de saída:** | `Produto { idProduto, nome, precoDiario, categoria, status }` |
| **Descrição da lógica:** | 1. Validar formato do idProduto<br>2. Consultar produto no repositório por ID<br>3. Se encontrado, retornar dados do produto<br>4. Se não encontrado, retornar erro "Produto inexistente" |

---

##### **Operação: verificarDisponibilidadeProduto()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `idProduto: String`<br>`dataInicio: Date`<br>`dataFim: Date` |
| **Dados de saída:** | `Disponibilidade { disponivel: Boolean, motivo: String }` |
| **Descrição da lógica:** | 1. Validar se `dataInicio <= dataFim`<br>2. Consultar locações ativas do produto no período solicitado<br>3. Verificar se há sobreposição de datas<br>4. Se sem conflito, retornar `{ disponivel: true }`<br>5. Se houver conflito, retornar `{ disponivel: false, motivo: "Período indisponível" }` |

---

##### **Operação: obterTipoProduto()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `idProduto: String` |
| **Dados de saída:** | `tipoProduto: String` (ex: "Automóvel" ou "Eletrônico") |
| **Descrição da lógica:** | 1. Recuperar produto por ID<br>2. Extrair campo categoria/tipo<br>3. Validar se tipo é reconhecido no sistema<br>4. Retornar tipo do produto |

---

#### **Serviço: LocacaoService**

**Objetivo:** Orquestrar o processo de locação, coordenando validação de prazos, verificação de disponibilidade de produtos e registro da locação com status inicial apropriado.

---

##### **Operação: validarPrazoLocacao()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `dataInicio: Date`<br>`dataFim: Date` |
| **Dados de saída:** | `PrazoValidado { dataInicio, dataFim, diasLocacao }` |
| **Descrição da lógica:** | 1. Validar se `dataInicio >= data atual`<br>2. Validar se `dataFim > dataInicio`<br>3. Calcular quantidade de dias de locação<br>4. Retornar objeto com dados validados |

---

##### **Operação: iniciarLocacao()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `idUsuario: String`<br>`idProduto: String`<br>`dataInicio: Date`<br>`dataFim: Date` |
| **Dados de saída:** | `LocacaoRascunho { idLocacao, idUsuario, idProduto, prazo, valorParcial, status }` |
| **Descrição da lógica:** | 1. Validar se usuário existe e está autenticado<br>2. Chamar `validarPrazoLocacao(dataInicio, dataFim)`<br>3. Chamar `ProdutoService.consultarProduto(idProduto)`<br>4. Chamar `ProdutoService.verificarDisponibilidadeProduto(idProduto, dataInicio, dataFim)`<br>5. Se indisponível, chamar `NotificacaoService.notificarIndisponibilidade()` e retornar erro<br>6. Calcular `valorParcial = diasLocacao × precoDiario`<br>7. Criar locação em estado "EM_PREENCHIMENTO"<br>8. Retornar `LocacaoRascunho` com `idLocacao` gerado |

---

##### **Operação: registrarLocacao()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `idLocacao: String` |
| **Dados de saída:** | `Locacao { idLocacao, usuario, produto, prazo, seguro, valorTotal, status, dataRegistro }` |
| **Descrição da lógica:** | 1. Recuperar locação rascunho por `idLocacao`<br>2. Validar se todos os dados obrigatórios estão preenchidos (produto, usuário, prazo)<br>3. Recomputar `valorTotal` (com seguro, se houver)<br>4. Definir status como "AGUARDANDO_PAGAMENTO"<br>5. Registrar data/hora de criação<br>6. Persistir locação no banco de dados<br>7. Retornar locação registrada |

---

#### **Serviço: SeguroService**

**Objetivo:** Gerenciar modalidades de seguro para produtos de locação e sua associação com locações, mantendo cálculos de prêmios e cobertura.

---

##### **Operação: listarSegurosDisponiveis()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `tipoProduto: String` |
| **Dados de saída:** | `Array<Seguro> { idSeguro, nome, cobertura, premioDiario, descricao, tipoProduto }` |
| **Descrição da lógica:** | 1. Validar se `tipoProduto` é reconhecido<br>2. Consultar base de seguros<br>3. Filtrar seguros ativos e compatíveis com `tipoProduto`<br>4. Retornar lista com detalhes de cada opção |

---

##### **Operação: calcularSeguroLocacao()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `idSeguro: String`<br>`diasLocacao: Number` |
| **Dados de saída:** | `CalculoSeguro { idSeguro, premioTotal, premioDiario }` |
| **Descrição da lógica:** | 1. Validar se `diasLocacao > 0`<br>2. Recuperar dados do seguro por ID<br>3. Calcular `premioTotal = diasLocacao × premioDiario`<br>4. Retornar cálculo do seguro |

---

##### **Operação: vincularSeguroNaLocacao()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `idLocacao: String`<br>`idSeguro: String` |
| **Dados de saída:** | `LocacaoAtualizada { idLocacao, idSeguro, premioTotal, valorTotal }` |
| **Descrição da lógica:** | 1. Validar se locação existe e está em status "EM_PREENCHIMENTO"<br>2. Validar compatibilidade entre seguro e tipo de produto da locação<br>3. Chamar `calcularSeguroLocacao()` para obter prêmio<br>4. Associar seguro à locação<br>5. Atualizar `valorTotal = valorParcial + premioTotal`<br>6. Persistir alteração na locação<br>7. Retornar locação atualizada |

---

#### **Serviço: NotificacaoService**

**Objetivo:** Fornecer mecanismos transversais de comunicação e notificação utilizáveis por diferentes serviços, padronizando mensagens e registros de auditoria.

---

##### **Operação: notificarIndisponibilidade()**

| Atributo | Descrição |
|---|---|
| **Dados de entrada:** | `idProduto: String`<br>`dataInicio: Date`<br>`dataFim: Date` |
| **Dados de saída:** | `Notificacao { mensagem: String, codigo: String, nivel: String, dataHora: Date }` |
| **Descrição da lógica:** | 1. Formatar mensagem com dados do produto e período solicitado<br>2. Gerar código de notificação (ex: "PRODUTO_INDISPONIVEL")<br>3. Definir nível de severidade (ex: "INFO")<br>4. Registrar evento em log/auditoria<br>5. Retornar notificação estruturada |

---

## 3. Classificação dos Serviços

| Serviço | Tipo | Justificativa |
|---|---|---|
| **ProdutoService** | Entidade | Encapsula regras e operações da entidade "Produto" (consulta, disponibilidade, tipo) |
| **LocacaoService** | Tarefa | Orquestra o processo de locação e coordena chamadas a Produto/Notificação e persistência da Locação |
| **SeguroService** | Entidade | Encapsula regras e operações da entidade "Seguro" e sua aplicação à locação |
| **NotificacaoService** | Utilitário | Funcionalidade transversal reutilizável (comunicação, logs) sem pertencer a uma única entidade |

---

## 4. Mapeamento de Operações para Serviços

| ID | Operação | Serviço | Tipo de Serviço |
|---|---|---|---|
| OP-01 | consultarProduto() | ProdutoService | Entidade |
| OP-02 | validarPrazoLocacao() | LocacaoService | Tarefa |
| OP-03 | verificarDisponibilidadeProduto() | ProdutoService | Entidade |
| OP-04 | iniciarLocacao() | LocacaoService | Tarefa |
| OP-05 | obterTipoProduto() | ProdutoService | Entidade |
| OP-06 | listarSegurosDisponiveis() | SeguroService | Entidade |
| OP-07 | calcularSeguroLocacao() | SeguroService | Entidade |
| OP-08 | vincularSeguroNaLocacao() | SeguroService | Entidade |
| OP-09 | registrarLocacao() | LocacaoService | Tarefa |
| OP-10 | notificarIndisponibilidade() | NotificacaoService | Utilitário |

---

## 5. Agrupamento de Operações por Entidade/Contexto

### 5.1 Contexto: PRODUTO

- OP-01: consultarProduto()
- OP-03: verificarDisponibilidadeProduto()
- OP-05: obterTipoProduto()

**Justificativa:** Todas as operações manipulam e consultam dados da entidade "Produto", mantendo alta coesão em torno do ciclo de vida e características do produto.

---

### 5.2 Contexto: LOCAÇÃO

- OP-02: validarPrazoLocacao()
- OP-04: iniciarLocacao()
- OP-09: registrarLocacao()

**Justificativa:** As operações compõem o fluxo principal do processo de negócio "Realizar Locação", desde a validação de prazos até o registro definitivo, caracterizando um serviço de orquestração.

---

### 5.3 Contexto: SEGURO

- OP-06: listarSegurosDisponiveis()
- OP-07: calcularSeguroLocacao()
- OP-08: vincularSeguroNaLocacao()

**Justificativa:** Todas as operações tratam da entidade "Seguro" e sua relação com a locação, desde listagem de opções até cálculo e associação.

---

### 5.4 Contexto: COMUNICAÇÃO (Notificações)

- OP-10: notificarIndisponibilidade()

**Justificativa:** Operação transversal que oferece funcionalidade reutilizável de comunicação com o usuário, independente de qual entidade a dispara.

---

## 6. Boas Práticas de Agrupamento e Nomenclatura

### 6.1 Agrupamento por Entidade e Contexto

- Operações foram agrupadas por **entidades do domínio** (Produto, Seguro) e por **processo de negócio** (Locação como orquestração).
- Serviços mantêm **alta coesão** (responsabilidades próximas) e **baixo acoplamento** (menos dependências).
- Evita-se dispersão de responsabilidades entre múltiplos serviços.

### 6.2 Nomenclatura

- Serviços nomeados com sufixo **Service** (`ProdutoService`, `LocacaoService`, `SeguroService`, `NotificacaoService`).
- Operações nomeadas com padrão **verbo no infinitivo + objeto** (`consultarProduto`, `verificarDisponibilidadeProduto`, `registrarLocacao`).
- Nomes descritivos em português, alinhados com o domínio do negócio.
- Parâmetros e retornos com tipos claramente identificados.
- Evita-se nomear operação como ação do usuário ("selecionar produto"); em vez disso, nomeia-se a ação do **sistema** ("consultar produto", "iniciar locação").

---

## 7. Dependências entre Serviços

### 7.1 Matriz de Dependências

| Serviço | Depende de | Tipo de Dependência |
|---|---|---|
| **LocacaoService** | ProdutoService | Consulta e verificação de disponibilidade |
| **LocacaoService** | SeguroService | Associação e cálculo de seguro (opcional) |
| **LocacaoService** | NotificacaoService | Comunicação de indisponibilidade |
| **SeguroService** | ProdutoService | Validação de tipo de produto (opcional) |
| **ProdutoService** | — | Nenhuma dependência |
| **NotificacaoService** | — | Nenhuma dependência (transversal) |

### 7.2 Diagrama de Dependências (Sem Ciclo)


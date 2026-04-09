# Análise de Serviços — LocaFácil (Processo TO-BE: “Realizar Locação”)

## 1. Introdução

Este documento apresenta a análise de serviços baseada no processo **TO-BE** do sistema **LocaFácil**, com foco no processo de negócio **“Realizar Locação”**. O objetivo é **identificar operações candidatas (operações que o sistema deve executar)** a partir das tarefas e decisões do processo, **agrupá-las por entidade do domínio ou contexto lógico**, e **definir serviços** (classificados como **serviço de entidade**, **serviço de tarefa** e **serviço utilitário**) com base em boas práticas de coesão, baixo acoplamento e nomenclatura consistente.


---

## 2. Operações Candidatas Identificadas

Com base no diagrama BPMN do processo TO-BE (“Realizar Locação”), foram identificadas as seguintes operações que o sistema deverá executar:

| ID | Operação (Sistema) | Descrição |
|---|---|---|
| OP-01 | consultarProduto(idProduto) | Sistema consulta e retorna os dados do produto escolhido |
| OP-02 | validarPrazoLocacao(dataInicio, dataFim) | Sistema valida regras do prazo solicitado para locação |
| OP-03 | verificarDisponibilidadeProduto(idProduto, dataInicio, dataFim) | Sistema valida se o produto está disponível no período informado |
| OP-04 | iniciarLocacao(idUsuario, idProduto, dataInicio, dataFim) | Sistema inicia uma locação (rascunho) com dados mínimos e regras aplicadas |
| OP-05 | obterTipoProduto(idProduto) | Sistema identifica o tipo/categoria do produto (ex.: Automóvel, Eletrônico) |
| OP-06 | listarSegurosDisponiveis(tipoProduto) | Sistema lista opções de seguro aplicáveis ao tipo de produto |
| OP-07 | calcularSeguroLocacao(idSeguro, diasLocacao) | Sistema calcula prêmio total do seguro para o prazo da locação |
| OP-08 | vincularSeguroNaLocacao(idLocacao, idSeguro) | Sistema associa seguro selecionado à locação |
| OP-09 | registrarLocacao(idLocacao) | Sistema persiste a locação com status inicial apropriado (ex.: “aguardando pagamento”) |
| OP-10 | notificarIndisponibilidade(idProduto, dataInicio, dataFim) | Sistema notifica o usuário sobre indisponibilidade e orienta próximos passos |

> Observação: as operações OP-01 e OP-02 substituem “Selecionar Produto” e “Informar Prazo” (ações do usuário) por operações do **sistema** correspondentes, conforme solicitado no laboratório.

---

## 3. Agrupamento de Operações por Entidade/Contexto

As operações foram agrupadas conforme entidades do domínio e contextos lógicos, buscando **alta coesão** (responsabilidades relacionadas juntas) e **baixo acoplamento** (dependências mínimas entre serviços).

### 3.1 Contexto: PRODUTO
- OP-01: consultarProduto
- OP-03: verificarDisponibilidadeProduto
- OP-05: obterTipoProduto

### 3.2 Contexto: LOCAÇÃO (Processo/Orquestração)
- OP-02: validarPrazoLocacao
- OP-04: iniciarLocacao
- OP-09: registrarLocacao

### 3.3 Contexto: SEGURO
- OP-06: listarSegurosDisponiveis
- OP-07: calcularSeguroLocacao
- OP-08: vincularSeguroNaLocacao

### 3.4 Contexto: COMUNICAÇÃO (Notificações)
- OP-10: notificarIndisponibilidade

---

## 4. Definição dos Serviços

### 4.1 ProdutoService (Serviço de Entidade)

**Objetivo:** encapsular operações sobre a entidade **Produto**, incluindo consulta de dados, identificação de tipo/categoria e verificação de disponibilidade, mantendo regras de negócio relativas ao catálogo e à agenda de locações do produto.

#### Operação 4.1.1: consultarProduto(idProduto)
- **Entrada:**  
  - `idProduto: String`
- **Saída:**  
  - `Produto { idProduto, nome, precoDiario, categoria, status }`
- **Fluxo Lógico:**
  1. Validar formato do `idProduto`
  2. Consultar produto por ID no repositório
  3. Se não encontrado, retornar erro de “produto inexistente”
  4. Retornar dados do produto

#### Operação 4.1.2: verificarDisponibilidadeProduto(idProduto, dataInicio, dataFim)
- **Entrada:**  
  - `idProduto: String`  
  - `dataInicio: Date`  
  - `dataFim: Date`
- **Saída:**  
  - `Disponibilidade { disponivel: Boolean, motivo: String? }`
- **Fluxo Lógico:**
  1. Validar se `dataInicio <= dataFim`
  2. Consultar locações existentes do produto no período
  3. Verificar conflitos de datas (sobreposição)
  4. Retornar `{disponivel: true}` se não houver conflito
  5. Caso contrário, retornar `{disponivel: false, motivo: "Conflito de período"}`

#### Operação 4.1.3: obterTipoProduto(idProduto)
- **Entrada:**  
  - `idProduto: String`
- **Saída:**  
  - `tipoProduto: String` (ex.: `"Automóvel"` ou `"Eletrônico"`)
- **Fluxo Lógico:**
  1. Consultar produto por ID
  2. Ler campo `categoria/tipo`
  3. Validar se o tipo está entre os valores reconhecidos
  4. Retornar tipo do produto

---

### 4.2 LocacaoService (Serviço de Tarefa)

**Objetivo:** **orquestrar** o processo de locação, coordenando validação de prazo, verificação de disponibilidade do produto e registro final da locação com status inicial adequado. Este serviço caracteriza-se como **serviço de tarefa** por compor e coordenar regras e operações de múltiplos contextos (Produto, Seguro, Locação).

#### Operação 4.2.1: validarPrazoLocacao(dataInicio, dataFim)
- **Entrada:**  
  - `dataInicio: Date`  
  - `dataFim: Date`
- **Saída:**  
  - `PrazoValidado { dataInicio, dataFim, diasLocacao }`
- **Fluxo Lógico:**
  1. Validar se `dataInicio` é maior ou igual à data atual
  2. Validar se `dataFim` é maior que `dataInicio`
  3. Calcular `diasLocacao`
  4. Retornar objeto com dados validados

> Justificativa para existir como operação: o TO-BE normalmente permite o usuário **informar e validar** o prazo antes de efetivar a locação (por exemplo, para simulação de preço e prevenção de conflitos).

#### Operação 4.2.2: iniciarLocacao(idUsuario, idProduto, dataInicio, dataFim)
- **Entrada:**  
  - `idUsuario: String`  
  - `idProduto: String`  
  - `dataInicio: Date`  
  - `dataFim: Date`
- **Saída:**  
  - `LocacaoRascunho { idLocacao, idUsuario, idProduto, prazo, valorParcial, status }`
- **Fluxo Lógico:**
  1. Validar se o usuário existe e está autorizado (ex.: autenticado)
  2. Executar `validarPrazoLocacao(dataInicio, dataFim)`
  3. Chamar `ProdutoService.consultarProduto(idProduto)` para obter dados do produto
  4. Chamar `ProdutoService.verificarDisponibilidadeProduto(idProduto, dataInicio, dataFim)`
  5. Se indisponível:
     - chamar `NotificacaoService.notificarIndisponibilidade(idProduto, dataInicio, dataFim)`
     - retornar erro/resultado indicando indisponibilidade
  6. Calcular `valorParcial = diasLocacao * precoDiario`
  7. Criar estrutura de locação em estado “rascunho”
  8. Definir status inicial como `"EM_PREENCHIMENTO"` (ou equivalente)
  9. Retornar `LocacaoRascunho` com `idLocacao`

#### Operação 4.2.3: registrarLocacao(idLocacao)
- **Entrada:**  
  - `idLocacao: String`
- **Saída:**  
  - `Locacao { idLocacao, usuario, produto, prazo, seguro?, valorTotal, status, dataRegistro }`
- **Fluxo Lógico:**
  1. Recuperar locação rascunho por `idLocacao`
  2. Validar consistência: produto, usuário e prazo preenchidos
  3. Se existir seguro vinculado, recomputar/validar valores (opcional)
  4. Definir status como `"AGUARDANDO_PAGAMENTO"`
  5. Registrar data/hora de criação
  6. Persistir locação no banco de dados
  7. Retornar locação registrada

---

### 4.3 SeguroService (Serviço de Entidade)

**Objetivo:** gerenciar a entidade **Seguro** (modalidades/coberturas) e sua aplicação em uma locação, incluindo listagem por tipo de produto, cálculo de prêmio e associação do seguro à locação.

#### Operação 4.3.1: listarSegurosDisponiveis(tipoProduto)
- **Entrada:**  
  - `tipoProduto: String` (ex.: `"Automóvel"`, `"Eletrônico"`)
- **Saída:**  
  - `Array<Seguro> { idSeguro, nome, cobertura, premioDiario, descricao, tipoProduto }`
- **Fluxo Lógico:**
  1. Validar se `tipoProduto` é reconhecido
  2. Consultar base de seguros
  3. Filtrar seguros **ativos** e compatíveis com `tipoProduto`
  4. Retornar lista de opções com detalhes

#### Operação 4.3.2: calcularSeguroLocacao(idSeguro, diasLocacao)
- **Entrada:**  
  - `idSeguro: String`  
  - `diasLocacao: Number`
- **Saída:**  
  - `CalculoSeguro { idSeguro, premioTotal, premioDiario }`
- **Fluxo Lógico:**
  1. Validar `diasLocacao > 0`
  2. Consultar seguro por ID
  3. Calcular `premioTotal = diasLocacao * premioDiario`
  4. Retornar cálculo do seguro

#### Operação 4.3.3: vincularSeguroNaLocacao(idLocacao, idSeguro)
- **Entrada:**  
  - `idLocacao: String`  
  - `idSeguro: String`
- **Saída:**  
  - `LocacaoAtualizada { idLocacao, idSeguro, premioTotal, valorTotal }`
- **Fluxo Lógico:**
  1. Validar se locação existe e está em status que permite alteração (ex.: `"EM_PREENCHIMENTO"`)
  2. Obter produto da locação e seu tipo (via dados da locação ou consulta ao ProdutoService)
  3. Validar compatibilidade: seguro aplicável ao tipo de produto
  4. Calcular prêmio total (`calcularSeguroLocacao`)
  5. Associar seguro à locação
  6. Atualizar `valorTotal = valorParcial + premioTotal`
  7. Persistir atualização (ou manter em rascunho, conforme projeto)
  8. Retornar dados da locação atualizada

> Observação de boas práticas: evita-se dependência circular entre `SeguroService` e `LocacaoService`. A atualização do agregado “Locação” pode ser feita pelo próprio `LocacaoService` (orquestrador) ou por repositório compartilhado, mas **sem** exigir que `SeguroService` “dependa” de `LocacaoService`.

---

### 4.4 NotificacaoService (Serviço Utilitário)

**Objetivo:** oferecer mecanismos transversais de **comunicação/notificação** reutilizáveis por diferentes serviços, padronizando mensagens e registros de evento (log/auditoria).

#### Operação 4.4.1: notificarIndisponibilidade(idProduto, dataInicio, dataFim)
- **Entrada:**  
  - `idProduto: String`  
  - `dataInicio: Date`  
  - `dataFim: Date`
- **Saída:**  
  - `Notificacao { mensagem: String, codigo: String, nivel: String, dataHora: Date }`
- **Fluxo Lógico:**
  1. Formatar mensagem com dados do produto e período solicitado
  2. Gerar código de notificação (ex.: `PRODUTO_INDISPONIVEL`)
  3. Registrar evento em log/auditoria
  4. Retornar notificação estruturada para exibição/uso pela interface

---

## 5. Classificação dos Serviços

| Serviço | Tipo | Justificativa |
|---|---|---|
| **ProdutoService** | Entidade | Encapsula regras e operações da entidade “Produto” (consulta, disponibilidade, tipo) |
| **LocacaoService** | Tarefa | Orquestra o processo de locação e coordena chamadas a Produto/Notificação e persistência da Locação |
| **SeguroService** | Entidade | Encapsula regras e operações da entidade “Seguro” e sua aplicação à locação |
| **NotificacaoService** | Utilitário | Funcionalidade transversal reutilizável (comunicação, logs) sem pertencer a uma única entidade |

---

## 6. Mapeamento de Operações para Serviços

| ID | Operação | Serviço | Tipo de Serviço |
|---|---|---|---|
| OP-01 | consultarProduto | ProdutoService | Entidade |
| OP-02 | validarPrazoLocacao | LocacaoService | Tarefa |
| OP-03 | verificarDisponibilidadeProduto | ProdutoService | Entidade |
| OP-04 | iniciarLocacao | LocacaoService | Tarefa |
| OP-05 | obterTipoProduto | ProdutoService | Entidade |
| OP-06 | listarSegurosDisponiveis | SeguroService | Entidade |
| OP-07 | calcularSeguroLocacao | SeguroService | Entidade |
| OP-08 | vincularSeguroNaLocacao | SeguroService | Entidade |
| OP-09 | registrarLocacao | LocacaoService | Tarefa |
| OP-10 | notificarIndisponibilidade | NotificacaoService | Utilitário |

---

## 7. Boas Práticas de Agrupamento e Nomenclatura

### 7.1 Agrupamento por Entidade e Contexto
- Operações foram agrupadas por **entidades do domínio** (Produto, Seguro) e por **processo de negócio** (Locação como orquestração).
- Serviços mantêm **alta coesão** (responsabilidades próximas) e **baixo acoplamento** (menos dependências).

### 7.2 Nomenclatura
- Serviços com sufixo **Service** (`ProdutoService`, `LocacaoService`, etc.).
- Operações com padrão **verbo + objeto** (`consultarProduto`, `verificarDisponibilidadeProduto`, `registrarLocacao`).
- Evita-se nomear operação como ação do usuário (“selecionar produto”); em vez disso, nomeia-se a ação do **sistema** (“consultar produto”, “iniciar locação”).

---

## 8. Dependências entre Serviços (Visão Ajustada)

### LocacaoService
- **Depende de:** ProdutoService (consulta e disponibilidade)
- **Depende de:** NotificacaoService (comunicação de indisponibilidade)
- **Pode depender de:** SeguroService (quando o processo exigir seguro)

### SeguroService
- **Depende de:** ProdutoService (apenas para validação de compatibilidade por tipo, se necessário)  
  > Alternativa: obter tipo via dados já presentes na locação para reduzir dependência.

### ProdutoService
- **Dependências:** nenhuma (dentro do domínio descrito)

### NotificacaoService
- **Dependências:** nenhuma (transversal)

#### Diagrama de Dependências (sem ciclo)

```
┌────��─────────────────────────────────────────────┐
│      LocacaoService (Orquestrador Principal)     │
│                                                  │
│  - validarPrazoLocacao()                         │
│  - iniciarLocacao()                              │
│  - registrarLocacao()                            │
└───────────────┬───────────────────┬──────────────┘
                │                   │
         requer │                   │ requer (quando aplicável)
                ▼                   ▼
     ┌─────────────────────┐  ┌──────────────────────┐
     │ ProdutoService       │  │ SeguroService         │
     │ (Entidade)           │  │ (Entidade)            │
     │ - consultarProduto() │  │ - listarSeguros...()  │
     │ - verificarDisp...() │  │ - calcularSeguro...() │
     │ - obterTipo...()     │  │ - vincularSeguro...() │
     └──────���────┬─────────┘  └──────────────────────┘
                 │
                 │ (opcional)
                 ▼
     ┌──────────────────────────────┐
     │ NotificacaoService            │
     │ (Utilitário/Transversal)      │
     │ - notificarIndisponibilidade()│
     └──────────────────────────────┘
```


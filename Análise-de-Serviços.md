# Análise de Serviços — LocaFácil

## 1. Introdução

Este documento apresenta a análise de serviços baseada no processo TO-BE do sistema LocaFácil. O objetivo é identificar operações candidatas a serviço a partir do processo de negócio "Realizar Locação", agrupá-las por contexto lógico e entidade do domínio, e defini-las como serviços de entidade, tarefa ou utilitário, conforme os princípios de Engenharia de Software Baseada em Componentes (ESBC).

---

## 2. Operações Candidatas Identificadas

Com base no diagrama BPMN do processo TO-BE (Realizar Locação), foram identificadas as seguintes operações que o sistema deverá executar:

| ID | Operação | Descrição |
|---|---|---|
| OP-01 | Selecionar Produto | Usuário seleciona o produto desejado para locação |
| OP-02 | Informar Prazo de Locação | Usuário define período de início e fim da locação |
| OP-03 | Verificar Disponibilidade | Sistema valida se produto está disponível no período |
| OP-04 | Iniciar Locação | Sistema inicia novo registro de locação |
| OP-05 | Identificar Tipo de Produto | Sistema determina se produto é automóvel ou eletrônico |
| OP-06 | Listar Opções de Seguro | Sistema apresenta modalidades de seguro disponíveis |
| OP-07 | Vincular Seguro | Sistema associa seguro selecionado à locação |
| OP-08 | Registrar Locação | Sistema persiste a locação com status "aguardando pagamento" |
| OP-09 | Informar Indisponibilidade | Sistema comunica ao usuário que produto não está disponível |

---

## 3. Agrupamento de Operações por Entidade/Contexto

As operações foram agrupadas conforme as entidades e contextos lógicos do domínio:

### 3.1 Contexto: PRODUTO
- OP-01: Selecionar Produto
- OP-03: Verificar Disponibilidade
- OP-05: Identificar Tipo de Produto

### 3.2 Contexto: LOCAÇÃO
- OP-02: Informar Prazo de Locação
- OP-04: Iniciar Locação
- OP-08: Registrar Locação

### 3.3 Contexto: SEGURO
- OP-06: Listar Opções de Seguro
- OP-07: Vincular Seguro

### 3.4 Contexto: NOTIFICAÇÃO/ERRO
- OP-09: Informar Indisponibilidade

---

## 4. Definição dos Serviços

### 4.1 ProdutoService (Serviço de Entidade)

**Objetivo:** Gerenciar operações relacionadas ao catálogo de produtos disponíveis para locação, incluindo seleção, consulta de detalhes e verificação de disponibilidade.

#### Operação 4.1.1: selecionarProduto(idProduto)
- **Entrada:** idProduto: String
- **Saída:** Produto selecionado { idProduto, nome, preço_diário, categoria }
- **Fluxo Lógico:**
  1. Validar se idProduto existe no banco
  2. Buscar dados do produto
  3. Retornar dados ou erro se não encontrado

#### Operação 4.1.2: verificarDisponibilidade(idProduto, dataInicio, dataFim)
- **Entrada:** idProduto: String, dataInicio: Date, dataFim: Date
- **Saída:** Boolean (true se disponível, false caso contrário)
- **Fluxo Lógico:**
  1. Validar datas (dataInicio <= dataFim)
  2. Consultar locações existentes do produto
  3. Verificar se há conflito de período
  4. Retornar disponibilidade

#### Operação 4.1.3: obterTipoProduto(idProduto)
- **Entrada:** idProduto: String
- **Saída:** String ("Automóvel" ou "Eletrônico")
- **Fluxo Lógico:**
  1. Buscar produto por ID
  2. Retornar campo categoria/tipo
  3. Validar se tipo é reconhecido

---

### 4.2 LocacaoService (Serviço de Tarefa)

**Objetivo:** Orquestrar o ciclo de vida da locação, coordenando a seleção de produto, informação de prazos, inicialização e registro da locação com status apropriado.

#### Operação 4.2.1: informarPrazo(dataInicio, dataFim)
- **Entrada:** dataInicio: Date, dataFim: Date
- **Saída:** Object { dataInicio, dataFim, diasLocacao }
- **Fluxo Lógico:**
  1. Validar se dataInicio é >= data atual
  2. Validar se dataFim > dataInicio
  3. Calcular número de dias
  4. Retornar objeto com dados validados

#### Operação 4.2.2: iniciarLocacao(idUsuario, idProduto, prazo)
- **Entrada:** idUsuario: String, idProduto: String, prazo: Object
- **Saída:** idLocacao: String
- **Fluxo Lógico:**
  1. Validar se usuário existe e está autenticado
  2. Validar se produto existe
  3. Criar novo registro de locação em memória
  4. Gerar ID único da locação
  5. Retornar idLocacao

#### Operação 4.2.3: registrarLocacao(idLocacao, dadosLocacao)
- **Entrada:** idLocacao: String, dadosLocacao: Object
- **Saída:** Locacao { id, usuário, produto, prazo, seguro, status, dataRegistro }
- **Fluxo Lógico:**
  1. Validar dados da locação
  2. Definir status como "aguardando pagamento"
  3. Registrar data/hora de criação
  4. Persistir no banco de dados
  5. Retornar locação registrada

---

### 4.3 SeguroService (Serviço de Entidade)

**Objetivo:** Gerenciar modalidades de seguro para automóveis e associá-las a locações específicas, mantendo controle de cobertura e prêmios.

#### Operação 4.3.1: listarOpcoesSegurosDisponiveis()
- **Entrada:** Nenhum
- **Saída:** Array<Seguro> { id, nome, cobertura, prêmio_diário, descrição }
- **Fluxo Lógico:**
  1. Consultar base de dados de seguros
  2. Filtrar apenas seguros ativos
  3. Retornar lista completa com detalhes

#### Operação 4.3.2: vincularSeguro(idLocacao, idSeguro)
- **Entrada:** idLocacao: String, idSeguro: String
- **Saída:** Object { idLocacao, idSeguro, prêmio_total, valor_com_seguro }
- **Fluxo Lógico:**
  1. Validar se locação existe
  2. Validar se seguro existe
  3. Verificar se produto é automóvel
  4. Calcular prêmio total (dias * prêmio_diário)
  5. Associar seguro à locação
  6. Atualizar valor total da locação
  7. Retornar dados da associação

---

### 4.4 NotificacaoService (Serviço Utilitário)

**Objetivo:** Fornecer mecanismos de notificação e tratamento de erros transversais ao sistema, como indisponibilidade de produtos.

#### Operação 4.4.1: notificarIndisponibilidade(idProduto, dataInicio, dataFim)
- **Entrada:** idProduto: String, dataInicio: Date, dataFim: Date
- **Saída:** Object { mensagem: String, status: String }
- **Fluxo Lógico:**
  1. Formatar mensagem com dados do produto
  2. Indicar período solicitado
  3. Sugerir datas alternativas (se aplicável)
  4. Retornar mensagem estruturada
  5. Registrar evento em log

---

## 5. Classificação dos Serviços

| Serviço | Tipo | Justificativa |
|---|---|---|
| **ProdutoService** | Entidade | Encapsula operações sobre a entidade "Produto", com responsabilidades bem definidas |
| **LocacaoService** | Tarefa | Orquestra múltiplas operações relacionadas ao processo de locação |
| **SeguroService** | Entidade | Encapsula lógica específica da entidade "Seguro" e sua associação com locações |
| **NotificacaoService** | Utilitário | Fornece funcionalidades transversais de notificação e tratamento de erros |

---

## 6. Mapeamento de Operações para Serviços

| ID | Operação | Serviço | Tipo |
|---|---|---|---|
| OP-01 | Selecionar Produto | ProdutoService | Entidade |
| OP-02 | Informar Prazo | LocacaoService | Tarefa |
| OP-03 | Verificar Disponibilidade | ProdutoService | Entidade |
| OP-04 | Iniciar Locação | LocacaoService | Tarefa |
| OP-05 | Identificar Tipo | ProdutoService | Entidade |
| OP-06 | Listar Opções Seguro | SeguroService | Entidade |
| OP-07 | Vincular Seguro | SeguroService | Entidade |
| OP-08 | Registrar Locação | LocacaoService | Tarefa |
| OP-09 | Informar Indisponibilidade | NotificacaoService | Utilitário |

---

## 7. Boas Práticas de Agrupamento e Nomenclatura

### Agrupamento por Contexto Lógico
- As operações foram agrupadas em torno de entidades de domínio (Produto, Locação, Seguro) ou responsabilidades transversais (Notificação)
- Cada serviço representa um conjunto coeso de funcionalidades relacionadas
- Evita-se dispersão de responsabilidades entre múltiplos serviços

### Nomenclatura
- Serviços nomeados com sufixo "Service" (ProdutoService, LocacaoService, etc.)
- Operações nomeadas com verbos no infinitivo (selecionarProduto, verificarDisponibilidade, etc.)
- Nomes descritivos em português, alinhados com o domínio do negócio
- Parâmetros e retornos com tipos claramente identificados

---
## 8. Dependências entre Serviços

### LocacaoService
- **Depende de:** ProdutoService (para verificar disponibilidade)
- **Depende de:** SeguroService (para vincular seguro quando necessário)

### SeguroService
- **Depende de:** LocacaoService (para atualizar valor total)
- **Depende de:** ProdutoService (para validar tipo de produto)

### NotificacaoService
- **Dependências:** Nenhuma (serviço transversal)

### ProdutoService
- **Dependências:** Nenhuma (independente)

#### Diagrama de Dependências

```
┌──────────────────────────────────────────────────┐
│      LocacaoService (Orquestrador Principal)     │
│                                                  │
│  - informarPrazo()                               │
│  - iniciarLocacao()                              │
│  - registrarLocacao()                            │
└────────────────┬──────────────────┬──────────────┘
                 │                  │
          requer │                  │ requer
                 ▼                  ▼
    ┌────────────────────┐   ┌──────────────────────┐
    │ ProdutoService     │   │ SeguroService        │
    │ (Entidade)         │   │ (Entidade)           │
    │                    │   │                      │
    │ - selecionar()     │   │ - listarOpcoes()     │
    │ - verificar()      │   │ - vincular()         │
    │ - obterTipo()      │   │                      │
    │                    │   │ requer ─────────────►│
    │ ✓ Independente     │   └──────────────────────┘
    └────────────────────┘           ▲
                                     │ requer
                                     │

┌────────────────────────────────────┐
│   NotificacaoService               │
│   (Serviço Utilitário/Transversal) │
│                                    │
│   - notificarIndisponibilidade()   │
│                                    │
│   ✓ Sem dependências               │
│   ✓ Reutilizável                   │
└────────────────────────────────────┘
```

---

## 9. Conclusão

A análise de serviços realizada para o sistema LocaFácil resultou na definição de quatro serviços bem delimitados, que cobrem todas as operações do processo TO-BE "Realizar Locação". Esta estruturação segue os princípios de ESBC, promovendo modularidade, reutilização, coesão e baixo acoplamento entre componentes. Os serviços definem contratos claros de entrada/saída e fluxos lógicos, facilitando tanto a implementação quanto a evolução futura do sistema.

---

## Documento Completo

Para visualizar a análise completa com formatação detalhada, consulte o arquivo **Analise_Servicos_LocaFacil.docx** no repositório.
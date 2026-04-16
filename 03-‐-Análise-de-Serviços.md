# Análise de Serviços - LocaFácil
 
## 1. Objetivo do Documento
 
Este documento apresenta a **análise de serviços** baseada no processo **TO-BE** do sistema **LocaFácil**, com foco no processo de negócio **"Realizar Locação"**. O objetivo é **identificar operações candidatas**, **agrupá-las por entidade do domínio**, definir serviços e classificá-los como **serviço de entidade**, **serviço de tarefa** ou **serviço utilitário**, seguindo as boas práticas de **Engenharia de Software Baseada em Componentes (ESBC)**.
 
---
 
## 2. Identificação de Operações Candidatas
 
Com base no diagrama BPMN do processo TO-BE ("Realizar Locação"), foram identificadas as seguintes operações que o sistema deverá executar:
 
| ID | Tarefa do Processo (TO-BE) | Operação (Sistema) | Descrição |
|:---:|:---|:---|:---|
| OP-01 | Usuário seleciona o produto para locação | `consultarProduto()` | Sistema consulta e retorna os dados do produto escolhido |
| OP-02 | Usuário informa o prazo/período da locação | `validarPrazoLocacao()` | Sistema valida regras do prazo solicitado para locação |
| OP-03 | Sistema verifica disponibilidade do produto no período | `verificarDisponibilidadeProduto()` | Sistema valida se o produto está disponível no período informado |
| OP-04 | Sistema inicia/solicita abertura da locação | `iniciarLocacao()` | Sistema inicia uma locação (rascunho) com dados mínimos e regras aplicadas |
| OP-05 | Sistema identifica o tipo/categoria do produto | `obterTipoProduto()` | Sistema identifica o tipo/categoria do produto (ex.: Automóvel, Eletrônico) |
| OP-06 | Sistema apresenta opções de seguro (quando aplicável) | `listarSegurosDisponiveis()` | Sistema lista opções de seguro aplicáveis ao tipo de produto |
| OP-07 | Usuário seleciona seguro e o sistema associa à locação | `vincularSeguroNaLocacao()` | Sistema associa seguro selecionado à locação |
| OP-08 | Sistema calcula valor do seguro no período | `calcularSeguroLocacao()` | Sistema calcula prêmio total do seguro para o prazo da locação |
| OP-09 | Sistema registra/confirma solicitação de locação | `registrarLocacao()` | Sistema persiste a locação com status inicial apropriado (ex.: "aguardando pagamento") |
 
> **Observação:** As operações foram extraídas a partir das tarefas do processo TO-BE, convertendo cada tarefa em uma **capacidade do sistema** (verbo + objeto). Quando a tarefa era atribuída ao "usuário" (ex.: selecionar produto), a operação foi modelada como aquilo que o **sistema precisa fazer** ao receber a ação do usuário.
 
---
 
## 3. Agrupamento de Operações por Entidade/Contexto Lógico
 
As operações candidatas foram agrupadas por **entidade do domínio** e **contexto lógico**, mantendo alta coesão e baixo acoplamento entre as responsabilidades. A tabela a seguir resume o agrupamento:
 
| Contexto | Operações Associadas | Justificativa |
|:---|:---|:---|
| **PRODUTO** | OP-01, OP-03, OP-05 | Todas as operações manipulam e consultam dados da entidade "Produto", mantendo alta coesão em torno do ciclo de vida e características do produto. |
| **LOCAÇÃO** | OP-02, OP-04, OP-09 | As operações compõem o fluxo principal do processo de negócio "Realizar Locação", desde a validação de prazos até o registro definitivo, caracterizando um serviço de orquestração. |
| **SEGURO** | OP-06, OP-07, OP-08 | Todas as operações tratam da entidade "Seguro" e sua relação com a locação, desde listagem de opções até cálculo e associação. |
 
---
 
## 4. Serviços Identificados e Classificação
 
A partir do agrupamento de operações, foram identificados **3 serviços principais**. Cada serviço é responsável por um conjunto coeso de operações relacionadas a uma entidade ou contexto lógico do negócio.
 
### 4.1 Serviço: ProdutoService
 
| Campo | Descrição |
|:---|:---|
| **Tipo** | Serviço de Entidade |
| **Objetivo** | Gerenciar operações relacionadas ao catálogo de produtos disponíveis para locação, incluindo consulta de dados, verificação de disponibilidade e identificação de tipo/categoria. |
| **Operações** | `consultarProduto()`, `verificarDisponibilidadeProduto()`, `obterTipoProduto()` |
| **Responsabilidades** | Encapsular regras e operações da entidade "Produto"; Manter integridade dos dados de produto; Validar disponibilidade em períodos específicos. |
| **Justificativa** | Concentra todas as operações que manipulam a entidade "Produto", oferecendo alta coesão e facilitando manutenção e reutilização. |
 
---
 
### 4.2 Serviço: LocacaoService
 
| Campo | Descrição |
|:---|:---|
| **Tipo** | Serviço de Tarefa (Orquestrador) |
| **Objetivo** | Orquestrar o processo de locação, coordenando validação de prazos, verificação de disponibilidade de produtos e registro da locação com status inicial apropriado. |
| **Operações** | `validarPrazoLocacao()`, `iniciarLocacao()`, `registrarLocacao()` |
| **Responsabilidades** | Coordenar chamadas a outros serviços (Produto, Seguro); Validar regras de negócio do processo; Gerenciar persistência da locação. |
| **Justificativa** | Atua como orquestrador do processo de negócio principal, coordenando múltiplos serviços e mantendo a lógica de fluxo centralizada. |
 
---
 
### 4.3 Serviço: SeguroService
 
| Campo | Descrição |
|:---|:---|
| **Tipo** | Serviço de Entidade |
| **Objetivo** | Gerenciar modalidades de seguro para produtos de locação e sua associação com locações, mantendo cálculos de prêmios e cobertura. |
| **Operações** | `listarSegurosDisponiveis()`, `vincularSeguroNaLocacao()`, `calcularSeguroLocacao()` |
| **Responsabilidades** | Encapsular regras e operações da entidade "Seguro"; Calcular prêmios com precisão; Validar compatibilidade entre seguro e produto. |
| **Justificativa** | Concentra todas as operações relacionadas a seguros, permitindo evolução independente dessa funcionalidade e reutilização em outros contextos. |
 
---
 
## 5. Descrição Detalhada de Serviços
 
Esta seção apresenta a especificação completa de cada serviço, detalhando suas operações, dados de entrada, dados de saída e fluxo lógico.
 
---
 
### 5.1 Serviço: ProdutoService
 
#### Operação: `consultarProduto()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Consultar e retornar os dados completos de um produto específico. |
| **Dados de Entrada** | `idProduto: String` |
| **Dados de Saída** | `Produto { idProduto, nome, precoDiario, categoria, status }` |
| **Descrição da Lógica** | 1. Validar formato do `idProduto` <br> 2. Consultar produto no repositório por ID <br> 3. Se encontrado, retornar dados do produto <br> 4. Se não encontrado, retornar erro "Produto inexistente" |
| **Pré-condições** | O `idProduto` não pode ser nulo ou vazio |
| **Pós-condições** | Um objeto `Produto` válido é retornado ou um erro é lançado |
 
---
 
#### Operação: `verificarDisponibilidadeProduto()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Validar se um produto está disponível para um período específico. |
| **Dados de Entrada** | `idProduto: String` <br> `dataInicio: Date` <br> `dataFim: Date` |
| **Dados de Saída** | `Disponibilidade { disponivel: Boolean, motivo: String }` |
| **Descrição da Lógica** | 1. Validar se `dataInicio <= dataFim` <br> 2. Consultar locações ativas do produto no período solicitado <br> 3. Verificar se há sobreposição de datas com locações existentes <br> 4. Se sem conflito, retornar `{ disponivel: true }` <br> 5. Se houver conflito, retornar `{ disponivel: false, motivo: "Período indisponível" }` |
| **Pré-condições** | O produto deve existir no sistema; `dataInicio` deve ser >= data atual |
| **Pós-condições** | Um objeto `Disponibilidade` é retornado indicando a disponibilidade ou razão da indisponibilidade |
 
---
 
#### Operação: `obterTipoProduto()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Identificar e retornar o tipo/categoria de um produto. |
| **Dados de Entrada** | `idProduto: String` |
| **Dados de Saída** | `tipoProduto: String` (ex: "Automóvel" ou "Eletrônico") |
| **Descrição da Lógica** | 1. Recuperar produto por ID <br> 2. Extrair campo `categoria`/`tipo` <br> 3. Validar se tipo é reconhecido no sistema <br> 4. Retornar tipo do produto |
| **Pré-condições** | O produto deve existir no sistema |
| **Pós-condições** | Uma string representando o tipo de produto é retornada |
 
---
 
### 5.2 Serviço: LocacaoService
 
#### Operação: `validarPrazoLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Validar e processar o prazo solicitado para uma locação. |
| **Dados de Entrada** | `dataInicio: Date` <br> `dataFim: Date` |
| **Dados de Saída** | `PrazoValidado { dataInicio, dataFim, diasLocacao }` |
| **Descrição da Lógica** | 1. Validar se `dataInicio >= data atual` <br> 2. Validar se `dataFim > dataInicio` <br> 3. Calcular quantidade de dias: `diasLocacao = dataFim - dataInicio` <br> 4. Retornar objeto com dados validados |
| **Pré-condições** | As datas devem estar em formato válido; `dataInicio` não pode ser no passado |
| **Pós-condições** | Um objeto `PrazoValidado` com o número de dias é retornado ou um erro é lançado |
 
---
 
#### Operação: `iniciarLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Iniciar uma locação com status "rascunho" após validações básicas. |
| **Dados de Entrada** | `idUsuario: String` <br> `idProduto: String` <br> `dataInicio: Date` <br> `dataFim: Date` |
| **Dados de Saída** | `LocacaoRascunho { idLocacao, idUsuario, idProduto, prazo, valorParcial, status }` |
| **Descrição da Lógica** | 1. Validar se usuário existe e está autenticado <br> 2. Chamar `validarPrazoLocacao(dataInicio, dataFim)` <br> 3. Chamar `ProdutoService.consultarProduto(idProduto)` para obter dados <br> 4. Chamar `ProdutoService.verificarDisponibilidadeProduto()` <br> 5. Se indisponível, retornar erro <br> 6. Calcular `valorParcial = diasLocacao × precoDiario` <br> 7. Criar locação em estado "EM_PREENCHIMENTO" com `idLocacao` único <br> 8. Retornar `LocacaoRascunho` |
| **Pré-condições** | Usuário deve existir e estar autenticado; Produto deve estar disponível |
| **Pós-condições** | Uma locação em estado "EM_PREENCHIMENTO" é criada; Um `idLocacao` único é gerado |
 
---
 
#### Operação: `registrarLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Finalizar e registrar uma locação no sistema com status apropriado. |
| **Dados de Entrada** | `idLocacao: String` |
| **Dados de Saída** | `Locacao { idLocacao, usuario, produto, prazo, seguro, valorTotal, status, dataRegistro }` |
| **Descrição da Lógica** | 1. Recuperar locação rascunho por `idLocacao` <br> 2. Validar se todos dados obrigatórios estão preenchidos <br> 3. Recomputar `valorTotal` (com seguro, se houver) <br> 4. Definir status como "AGUARDANDO_PAGAMENTO" <br> 5. Registrar data/hora de criação <br> 6. Persistir locação no banco de dados <br> 7. Retornar locação registrada |
| **Pré-condições** | Locação rascunho deve existir; Todos dados obrigatórios devem estar preenchidos |
| **Pós-condições** | Locação é persistida no banco de dados com status "AGUARDANDO_PAGAMENTO"; Retorna objeto `Locacao` completo |
 
---
 
### 5.3 Serviço: SeguroService
 
#### Operação: `listarSegurosDisponiveis()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Listar as modalidades de seguro disponíveis para um tipo de produto. |
| **Dados de Entrada** | `tipoProduto: String` |
| **Dados de Saída** | `Array<Seguro> { idSeguro, nome, cobertura, premioDiario, descricao, tipoProduto }` |
| **Descrição da Lógica** | 1. Validar se `tipoProduto` é reconhecido <br> 2. Consultar base de seguros <br> 3. Filtrar seguros ativos e compatíveis com `tipoProduto` <br> 4. Retornar lista com detalhes de cada opção |
| **Pré-condições** | O `tipoProduto` deve ser válido e reconhecido pelo sistema |
| **Pós-condições** | Uma lista (possivelmente vazia) de objetos `Seguro` é retornada |
 
---
 
#### Operação: `vincularSeguroNaLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Associar um seguro a uma locação específica e atualizar valores. |
| **Dados de Entrada** | `idLocacao: String` <br> `idSeguro: String` |
| **Dados de Saída** | `LocacaoAtualizada { idLocacao, idSeguro, premioTotal, valorTotal }` |
| **Descrição da Lógica** | 1. Validar se locação existe e está em status "EM_PREENCHIMENTO" <br> 2. Validar compatibilidade entre seguro e tipo de produto da locação <br> 3. Chamar `calcularSeguroLocacao()` para obter prêmio <br> 4. Associar seguro à locação <br> 5. Atualizar `valorTotal = valorParcial + premioTotal` <br> 6. Persistir alteração na locação <br> 7. Retornar locação atualizada |
| **Pré-condições** | Locação deve existir e estar em estado "EM_PREENCHIMENTO"; Seguro deve ser compatível com tipo de produto |
| **Pós-condições** | Seguro é associado à locação; `valorTotal` é recalculado; Alterações são persistidas |
 
---
 
#### Operação: `calcularSeguroLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Calcular o prêmio total do seguro para a duração da locação. |
| **Dados de Entrada** | `idSeguro: String` <br> `diasLocacao: Number` |
| **Dados de Saída** | `CalculoSeguro { idSeguro, premioTotal, premioDiario }` |
| **Descrição da Lógica** | 1. Validar se `diasLocacao > 0` <br> 2. Recuperar dados do seguro por ID <br> 3. Extrair `premioDiario` do registro de seguro <br> 4. Calcular `premioTotal = diasLocacao × premioDiario` <br> 5. Retornar cálculo do seguro |
| **Pré-condições** | Seguro deve existir; `diasLocacao` deve ser maior que zero |
| **Pós-condições** | Um objeto `CalculoSeguro` com o prêmio total é retornado |
 
---
 
## 6. Classificação dos Serviços
 
A tabela a seguir sintetiza a classificação de cada serviço de acordo com as categorias de ESBC:
 
| Serviço | Tipo | Justificativa |
|:---|:---|:---|
| **ProdutoService** | Serviço de Entidade | Encapsula regras e operações da entidade "Produto"; Oferece interface coesa para operações sobre produtos; Facilita reuso em múltiplos contextos. |
| **LocacaoService** | Serviço de Tarefa | Orquestra o processo de locação coordenando chamadas a Produto e Seguro; Centraliza a lógica do fluxo principal; Gerencia transições de estado e persistência. |
| **SeguroService** | Serviço de Entidade | Encapsula regras e operações da entidade "Seguro"; Isola lógica de cálculo de prêmios; Permite evolução independente da funcionalidade de seguros. |
 
---
 
## 7. Mapeamento de Operações para Serviços
 
A tabela a seguir detalha o mapeamento de cada operação candidata para seu serviço correspondente:
 
| ID | Operação | Serviço | Tipo de Serviço |
|:---:|:---|:---|:---|
| OP-01 | `consultarProduto()` | ProdutoService | Entidade |
| OP-02 | `validarPrazoLocacao()` | LocacaoService | Tarefa |
| OP-03 | `verificarDisponibilidadeProduto()` | ProdutoService | Entidade |
| OP-04 | `iniciarLocacao()` | LocacaoService | Tarefa |
| OP-05 | `obterTipoProduto()` | ProdutoService | Entidade |
| OP-06 | `listarSegurosDisponiveis()` | SeguroService | Entidade |
| OP-07 | `vincularSeguroNaLocacao()` | SeguroService | Entidade |
| OP-08 | `calcularSeguroLocacao()` | SeguroService | Entidade |
| OP-09 | `registrarLocacao()` | LocacaoService | Tarefa |
 
---
 
## 8. Dependências entre Serviços
 
### 8.1 Matriz de Dependências
 
| Serviço | Depende de | Tipo de Dependência | Descrição |
|:---|:---|:---|:---|
| **LocacaoService** | ProdutoService | Consulta e Validação | Requer `consultarProduto()` e `verificarDisponibilidade()` para iniciar locação |
| **LocacaoService** | SeguroService | Associação (Opcional) | Requer `listarSeguros()` e `vincularSeguro()` quando produto é automóvel |
| **SeguroService** | ProdutoService | Validação (Opcional) | Requer `obterTipoProduto()` para validar compatibilidade de seguro |
| **ProdutoService** | — | Nenhuma | Não depende de outros serviços |
 
---
 
### 8.2 Diagrama de Dependências
 
```mermaid
flowchart TD
 
classDef servico fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000,rx:5px,ry:5px;
 
C_Produto["ProdutoService<br>(Entidade)"]:::servico
C_Locacao["LocacaoService<br>(Tarefa)"]:::servico
C_Seguro["SeguroService<br>(Entidade)"]:::servico
 
C_Locacao -. "requer consultarProduto()<br>requer verificarDisponibilidade()" .-> C_Produto
C_Locacao -. "requer vincularSeguro()<br>requer listarSeguros()" .-> C_Seguro
C_Seguro -. "requer obterTipoProduto()" .-> C_Produto
```
 
---
 
## 9. Boas Práticas de Agrupamento e Nomenclatura
 
### 9.1 Agrupamento por Entidade e Contexto
 
✅ Operações foram agrupadas por **entidades do domínio** (Produto, Seguro) e por **processo de negócio** (Locação como orquestração)  
✅ Serviços mantêm **alta coesão** (responsabilidades próximas) e **baixo acoplamento** (menos dependências)  
✅ Evita-se dispersão de responsabilidades entre múltiplos serviços  
✅ Facilita evolução e manutenção independente de cada serviço  
 
### 9.2 Nomenclatura
 
✅ Serviços nomeados com sufixo **Service** (`ProdutoService`, `LocacaoService`, `SeguroService`)  
✅ Operações nomeadas com padrão **verbo no infinitivo + objeto** (`consultarProduto`, `verificarDisponibilidade`)  
✅ Nomes descritivos em português, alinhados com o domínio do negócio  
✅ Parâmetros e retornos com tipos claramente identificados  
✅ Evita-se nomear operação como ação do usuário ("selecionar produto"); em vez disso, nomeia-se a ação do **sistema** ("consultar produto", "iniciar locação")  
 
### 9.3 Separação de Responsabilidades
 
✅ Cada serviço responsável por uma entidade ou contexto bem definido  
✅ Serviços de entidade encapsulam regras de negócio específicas  
✅ Serviço de tarefa (orquestrador) coordena múltiplos serviços  
✅ Facilita testes, reutilização e evolução do sistema  
 
---
 
## 10. Conclusão
 
A análise de serviços para o processo **"Realizar Locação"** do sistema **LocaFácil** identificou **9 operações candidatas**, agrupadas em **3 serviços principais**, seguindo as boas práticas de **Engenharia de Software Baseada em Componentes (ESBC)**. 
 
O design dos serviços apresenta:
 
- ✅ **Alta Coesão:** Cada serviço agrupa operações relacionadas à mesma entidade ou contexto
- ✅ **Baixo Acoplamento:** Dependências claras e bem definidas entre serviços
- ✅ **Responsabilidades Bem Definidas:** Cada serviço possui objetivo claro e operações específicas
- ✅ **Facilidade de Manutenção:** Alterações em um serviço não afetam os demais (isolamento)
- ✅ **Reutilização:** Serviços podem ser integrados em outros contextos do sistema
Esta arquitetura fornece uma base sólida para a implementação das funcionalidades do sistema, facilitando a evolução contínua e a incorporação de novos requisitos.
 
---
 
## 📄 Documentos Relacionados
 
- **[Modelagem de Processo](./Modelagem-de-Processo-e-Especificação-de-Requisitos)** - Diagrama BPMN e requisitos funcionais
- **[Diagramas de Componentes](./Diagramas-de-Componentes)** - Arquitetura de componentes e interfaces
- **[Home](./Home)** - Visão geral do projeto LocaFácil
---
 
## 👥 Autores
 
| Nome | Matrícula |
|:---|:---|
| Raphael Garavati Herbert | 22.123.014-7 |
| Ana Carolina Lazzuri | 22.123.001-4 |
| Paulo Hudson | 22.222.013-9 |
| Nathan Gabriel da Fonseca Leite | 22.123.028-7 |
 
**Data:** Abril de 2026  
**Disciplina:** Laboratório de Engenharia de Software  
**Instituição:** Centro Universitário FEI
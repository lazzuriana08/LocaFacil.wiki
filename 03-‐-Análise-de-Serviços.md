# Análise de Serviços - LocaFácil
 
## 1. Objetivo do Documento
 
Este documento apresenta a **análise de serviços** baseada no processo **TO-BE** do sistema **LocaFácil**, com foco no processo de negócio **"Realizar Locação"** e suas operações relacionadas. O objetivo é **identificar operações candidatas**, **agrupá-las por entidade do domínio**, definir serviços e classificá-los como **serviço de entidade**, **serviço de tarefa** ou **serviço utilitário**, seguindo as boas práticas de **Engenharia de Software Baseada em Componentes (ESBC)**.
 
---
 
## 2. Identificação de Operações Candidatas
 
Com base no diagrama BPMN do processo TO-BE ("Realizar Locação") e casos de uso relacionados, foram identificadas as seguintes operações que o sistema deverá executar:
 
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
| OP-10 | Usuário escolhe método de pagamento | `listarMetodosPagamento()` | Sistema lista os métodos de pagamento disponíveis |
| OP-11 | Usuário informa dados de pagamento | `validarDadosPagamento()` | Sistema valida dados de pagamento (cartão, transferência, etc.) |
| OP-12 | Sistema processa pagamento com gateway | `processarPagamento()` | Sistema envia dados ao gateway de pagamento para processamento |
| OP-13 | Sistema recebe confirmação de pagamento | `confirmarPagamento()` | Sistema atualiza status da locação após confirmação de pagamento |
| OP-14 | Sistema gera comprovante de pagamento | `gerarComprovantePagamento()` | Sistema gera documento de confirmação da transação |
| OP-15 | Sistema consulta status de pagamento | `consultarStatusPagamento()` | Sistema permite consultar situação atual do pagamento de uma locação |
 
> **Observação:** As operações foram extraídas a partir das tarefas do processo TO-BE e dos casos de uso, convertendo cada tarefa em uma **capacidade do sistema** (verbo + objeto). Quando a tarefa era atribuída ao "usuário" (ex.: selecionar produto), a operação foi modelada como aquilo que o **sistema precisa fazer** ao receber a ação do usuário.
 
---
 
## 3. Agrupamento de Operações por Entidade/Contexto Lógico
 
As operações candidatas foram agrupadas por **entidade do domínio** e **contexto lógico**, mantendo alta coesão e baixo acoplamento entre as responsabilidades:
 
| Contexto | Operações Associadas | Justificativa |
|:---|:---|:---|
| **PRODUTO** | OP-01, OP-03, OP-05 | Todas as operações manipulam e consultam dados da entidade "Produto", mantendo alta coesão em torno do ciclo de vida e características do produto. |
| **LOCAÇÃO** | OP-02, OP-04, OP-09 | As operações compõem o fluxo principal do processo de negócio "Realizar Locação", desde a validação de prazos até o registro definitivo, caracterizando um serviço de orquestração. |
| **SEGURO** | OP-06, OP-07, OP-08 | Todas as operações tratam da entidade "Seguro" e sua relação com a locação, desde listagem de opções até cálculo e associação. |
| **PAGAMENTO** | OP-10, OP-11, OP-12, OP-13, OP-14, OP-15 | Todas as operações tratam do processo de pagamento, desde validação de dados até geração de comprovantes e consulta de status, formando um contexto coeso e independente. |
 
---
 
## 4. Serviços Identificados e Classificação
 
A partir do agrupamento de operações, foram identificados **4 serviços principais**. Cada serviço é responsável por um conjunto coeso de operações relacionadas a uma entidade ou contexto lógico do negócio.
 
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
| **Responsabilidades** | Coordenar chamadas a outros serviços (Produto, Seguro, Pagamento); Validar regras de negócio do processo; Gerenciar persistência e transições de estado da locação. |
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
 
### 4.4 Serviço: PagamentoService
 
| Campo | Descrição |
|:---|:---|
| **Tipo** | Serviço de Tarefa (Integradora) |
| **Objetivo** | Gerenciar o processo completo de pagamento, desde validação de dados até processamento com gateway externo, confirmação e geração de comprovantes. |
| **Operações** | `listarMetodosPagamento()`, `validarDadosPagamento()`, `processarPagamento()`, `confirmarPagamento()`, `gerarComprovantePagamento()`, `consultarStatusPagamento()` |
| **Responsabilidades** | Integrar com gateways de pagamento externos; Validar dados de transações; Gerenciar status de pagamentos; Coordenar com LocacaoService para atualizar status; Gerar documentos de comprovante. |
| **Justificativa** | Centraliza toda a lógica de pagamento, isolando a complexidade de integração externa e permitindo reutilização em múltiplos contextos (locações, outras transações). |
 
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
| **Dados de Saída** | `Produto { idProduto, nome, precoDiario, categoria, status, descricao }` |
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
| **Descrição da Lógica** | 1. Validar se `dataInicio <= dataFim` <br> 2. Validar se `dataInicio >= data atual` <br> 3. Consultar locações ativas do produto no período solicitado <br> 4. Verificar se há sobreposição de datas com locações existentes <br> 5. Se sem conflito, retornar `{ disponivel: true }` <br> 6. Se houver conflito, retornar `{ disponivel: false, motivo: "Período indisponível" }` |
| **Pré-condições** | O produto deve existir no sistema; `dataInicio` deve ser >= data atual; `dataFim > dataInicio` |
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
| **Dados de Saída** | `PrazoValidado { dataInicio, dataFim, diasLocacao: Number }` |
| **Descrição da Lógica** | 1. Validar se `dataInicio >= data atual` <br> 2. Validar se `dataFim > dataInicio` <br> 3. Calcular quantidade de dias: `diasLocacao = dataFim - dataInicio` <br> 4. Validar se número de dias está dentro dos limites permitidos <br> 5. Retornar objeto com dados validados |
| **Pré-condições** | As datas devem estar em formato válido; `dataInicio` não pode ser no passado |
| **Pós-condições** | Um objeto `PrazoValidado` com o número de dias é retornado ou um erro é lançado |
 
---
 
#### Operação: `iniciarLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Iniciar uma locação com status "rascunho" após validações básicas. |
| **Dados de Entrada** | `idUsuario: String` <br> `idProduto: String` <br> `dataInicio: Date` <br> `dataFim: Date` |
| **Dados de Saída** | `LocacaoRascunho { idLocacao, idUsuario, idProduto, prazo, valorParcial, status }` |
| **Descrição da Lógica** | 1. Validar se usuário existe e está autenticado <br> 2. Chamar `validarPrazoLocacao(dataInicio, dataFim)` <br> 3. Chamar `ProdutoService.consultarProduto(idProduto)` para obter dados <br> 4. Chamar `ProdutoService.verificarDisponibilidadeProduto()` <br> 5. Se indisponível, retornar erro <br> 6. Calcular `valorParcial = diasLocacao × precoDiario` <br> 7. Criar locação em estado "EM_PREENCHIMENTO" com `idLocacao` único <br> 8. Persistir rascunho em banco de dados <br> 9. Retornar `LocacaoRascunho` |
| **Pré-condições** | Usuário deve existir e estar autenticado; Produto deve estar disponível |
| **Pós-condições** | Uma locação em estado "EM_PREENCHIMENTO" é criada; Um `idLocacao` único é gerado e persistido |
 
---
 
#### Operação: `registrarLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Finalizar e registrar uma locação no sistema com status apropriado. |
| **Dados de Entrada** | `idLocacao: String` |
| **Dados de Saída** | `Locacao { idLocacao, usuario, produto, prazo, seguro, valorTotal, status, dataRegistro }` |
| **Descrição da Lógica** | 1. Recuperar locação rascunho por `idLocacao` <br> 2. Validar se todos dados obrigatórios estão preenchidos <br> 3. Recomputar `valorTotal` (com seguro, se houver) <br> 4. Definir status como "AGUARDANDO_PAGAMENTO" <br> 5. Registrar data/hora de criação <br> 6. Persistir locação no banco de dados <br> 7. Notificar PagamentoService sobre nova locação aguardando pagamento <br> 8. Retornar locação registrada |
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
| **Descrição da Lógica** | 1. Validar se `tipoProduto` é reconhecido <br> 2. Consultar base de seguros <br> 3. Filtrar seguros ativos e compatíveis com `tipoProduto` <br> 4. Ordenar por nome ou relevância <br> 5. Retornar lista com detalhes de cada opção |
| **Pré-condições** | O `tipoProduto` deve ser válido e reconhecido pelo sistema |
| **Pós-condições** | Uma lista (possivelmente vazia) de objetos `Seguro` é retornada |
 
---
 
#### Operação: `vincularSeguroNaLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Associar um seguro a uma locação específica e atualizar valores. |
| **Dados de Entrada** | `idLocacao: String` <br> `idSeguro: String` |
| **Dados de Saída** | `LocacaoAtualizada { idLocacao, idSeguro, premioTotal, valorTotal }` |
| **Descrição da Lógica** | 1. Validar se locação existe e está em status "EM_PREENCHIMENTO" <br> 2. Recuperar dados do seguro <br> 3. Chamar `ProdutoService.obterTipoProduto()` para validar compatibilidade <br> 4. Validar se seguro é compatível com tipo de produto da locação <br> 5. Chamar `calcularSeguroLocacao()` para obter prêmio <br> 6. Associar seguro à locação <br> 7. Atualizar `valorTotal = valorParcial + premioTotal` <br> 8. Persistir alteração na locação <br> 9. Retornar locação atualizada |
| **Pré-condições** | Locação deve existir e estar em estado "EM_PREENCHIMENTO"; Seguro deve ser compatível com tipo de produto |
| **Pós-condições** | Seguro é associado à locação; `valorTotal` é recalculado; Alterações são persistidas |
 
---
 
#### Operação: `calcularSeguroLocacao()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Calcular o prêmio total do seguro para a duração da locação. |
| **Dados de Entrada** | `idSeguro: String` <br> `diasLocacao: Number` |
| **Dados de Saída** | `CalculoSeguro { idSeguro, premioTotal, premioDiario }` |
| **Descrição da Lógica** | 1. Validar se `diasLocacao > 0` <br> 2. Recuperar dados do seguro por ID <br> 3. Extrair `premioDiario` do registro de seguro <br> 4. Calcular `premioTotal = diasLocacao × premioDiario` <br> 5. Aplicar descontos ou acréscimos conforme política <br> 6. Retornar cálculo do seguro |
| **Pré-condições** | Seguro deve existir; `diasLocacao` deve ser maior que zero |
| **Pós-condições** | Um objeto `CalculoSeguro` com o prêmio total é retornado |
 
---
 
### 5.4 Serviço: PagamentoService
 
#### Operação: `listarMetodosPagamento()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Listar os métodos de pagamento disponíveis para o cliente. |
| **Dados de Entrada** | `idUsuario: String` (opcional) |
| **Dados de Saída** | `Array<MetodoPagamento> { idMetodo, nome, tipo, descricao, ativo }` |
| **Descrição da Lógica** | 1. Consultar base de métodos de pagamento disponíveis <br> 2. Filtrar métodos ativos no sistema <br> 3. Retornar lista com detalhes de cada método (Cartão de crédito, Transferência bancária, Boleto, etc.) |
| **Pré-condições** | Nenhuma (operação pública) |
| **Pós-condições** | Uma lista de objetos `MetodoPagamento` é retornada |
 
---
 
#### Operação: `validarDadosPagamento()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Validar os dados de pagamento fornecidos pelo usuário antes de enviar ao gateway. |
| **Dados de Entrada** | `dadosPagamento: DadosPagamento` <br> `idMetodo: String` <br> `valor: Decimal` |
| **Dados de Saída** | `ValidacaoPagamento { valido: Boolean, mensagem: String }` |
| **Descrição da Lógica** | 1. Validar se método de pagamento é válido <br> 2. Validar se valor é positivo e maior que zero <br> 3. Se cartão: validar número, validade, CVV, titular <br> 4. Se transferência: validar dados bancários <br> 5. Se boleto: validar dados <br> 6. Retornar resultado da validação com mensagens de erro, se houver |
| **Pré-condições** | Os dados de pagamento devem estar em formato válido |
| **Pós-condições** | Um objeto `ValidacaoPagamento` indicando validade é retornado |
 
---
 
#### Operação: `processarPagamento()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Enviar dados de pagamento ao gateway externo para processamento. |
| **Dados de Entrada** | `idLocacao: String` <br> `dadosPagamento: DadosPagamento` <br> `idMetodo: String` <br> `valor: Decimal` |
| **Dados de Saída** | `ResultadoPagamento { idTransacao, statusPagamento, mensagem, dataProcessamento }` |
| **Descrição da Lógica** | 1. Chamar `validarDadosPagamento()` <br> 2. Se validação falhar, retornar erro <br> 3. Criptografar dados sensíveis <br> 4. Criar registro de transação com status "PROCESSANDO" <br> 5. Enviar dados ao gateway externo via API segura <br> 6. Aguardar resposta do gateway (com timeout) <br> 7. Registrar resposta do gateway (aprovado/recusado) <br> 8. Retornar resultado com ID de transação <br> 9. Em caso de falha de rede, manter em fila para reprocessamento |
| **Pré-condições** | Locação deve existir; Dados de pagamento devem ser válidos |
| **Pós-condições** | Uma transação é criada no banco de dados com status apropriado; Resultado do processamento é retornado |
 
---
 
#### Operação: `confirmarPagamento()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Confirmar o pagamento e atualizar o status da locação. |
| **Dados de Entrada** | `idTransacao: String` |
| **Dados de Saída** | `ConfirmacaoPagamento { idTransacao, statusPagamento, idLocacao, dataConfirmacao }` |
| **Descrição da Lógica** | 1. Recuperar transação por ID <br> 2. Validar se transação está com status "APROVADO" <br> 3. Recuperar locação associada <br> 4. Atualizar status da locação para "PAGA" <br> 5. Registrar data/hora de confirmação <br> 6. Gerar comprovante de pagamento <br> 7. Notificar LocacaoService sobre confirmação <br> 8. Persistir alterações <br> 9. Retornar confirmação com dados da transação |
| **Pré-condições** | Transação deve existir; Status deve ser "APROVADO" |
| **Pós-condições** | Status da locação é atualizado para "PAGA"; Comprovante é gerado; Notificações são enviadas |
 
---
 
#### Operação: `gerarComprovantePagamento()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Gerar documento de comprovante de pagamento. |
| **Dados de Entrada** | `idTransacao: String` <br> `idLocacao: String` |
| **Dados de Saída** | `ComprovantePagamento { idComprovante, numero, dataEmissao, pdf/html, descricaoItens }` |
| **Descrição da Lógica** | 1. Recuperar dados da transação <br> 2. Recuperar dados da locação <br> 3. Recuperar dados do cliente <br> 4. Recuperar dados do produto <br> 5. Recuperar dados do seguro (se houver) <br> 6. Gerar documento formatado com: numero do recibo, data, cliente, produto, período, seguro, valores (parcial, seguro, total) <br> 7. Persistir documento <br> 8. Enviar por email para cliente <br> 9. Retornar referência ao comprovante |
| **Pré-condições** | Transação deve estar confirmada; Locação deve existir |
| **Pós-condições** | Documento de comprovante é criado e armazenado; Email é enviado ao cliente |
 
---
 
#### Operação: `consultarStatusPagamento()`
 
| Campo | Descrição |
|:---|:---|
| **Objetivo** | Consultar o status atual de um pagamento. |
| **Dados de Entrada** | `idLocacao: String` |
| **Dados de Saída** | `StatusPagamento { idTransacao, statusPagamento, valor, dataProcessamento, metodo }` |
| **Descrição da Lógica** | 1. Recuperar locação por ID <br> 2. Recuperar transação de pagamento associada <br> 3. Se transação não existe, retornar status "PENDENTE" <br> 4. Retornar status atual da transação com detalhes |
| **Pré-condições** | Locação deve existir |
| **Pós-condições** | Objeto `StatusPagamento` com informações atuais é retornado |
 
---
 
## 6. Classificação dos Serviços
 
A tabela a seguir sintetiza a classificação de cada serviço de acordo com as categorias de ESBC:
 
| Serviço | Tipo | Justificativa |
|:---|:---|:---|
| **ProdutoService** | Serviço de Entidade | Encapsula regras e operações da entidade "Produto"; Oferece interface coesa para operações sobre produtos; Facilita reuso em múltiplos contextos. |
| **LocacaoService** | Serviço de Tarefa | Orquestra o processo de locação coordenando chamadas a Produto e Seguro; Centraliza a lógica do fluxo principal; Gerencia transições de estado e persistência. |
| **SeguroService** | Serviço de Entidade | Encapsula regras e operações da entidade "Seguro"; Isola lógica de cálculo de prêmios; Permite evolução independente da funcionalidade de seguros. |
| **PagamentoService** | Serviço de Tarefa | Orquestra o processo de pagamento coordenando validação, processamento e confirmação; Integra com gateways externos; Gerencia status de transações. |
 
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
| OP-10 | `listarMetodosPagamento()` | PagamentoService | Tarefa |
| OP-11 | `validarDadosPagamento()` | PagamentoService | Tarefa |
| OP-12 | `processarPagamento()` | PagamentoService | Tarefa |
| OP-13 | `confirmarPagamento()` | PagamentoService | Tarefa |
| OP-14 | `gerarComprovantePagamento()` | PagamentoService | Tarefa |
| OP-15 | `consultarStatusPagamento()` | PagamentoService | Tarefa |
 
---
 
## 8. Dependências entre Serviços
 
### 8.1 Matriz de Dependências
 
| Serviço | Depende de | Tipo de Dependência | Descrição |
|:---|:---|:---|:---|
| **LocacaoService** | ProdutoService | Consulta e Validação | Requer `consultarProduto()` e `verificarDisponibilidade()` para iniciar locação |
| **LocacaoService** | SeguroService | Associação (Opcional) | Requer `listarSeguros()` e `vincularSeguro()` quando produto é automóvel |
| **LocacaoService** | PagamentoService | Notificação de Status | Notifica quando locação está "AGUARDANDO_PAGAMENTO"; recebe confirmação de pagamento |
| **SeguroService** | ProdutoService | Validação (Opcional) | Requer `obterTipoProduto()` para validar compatibilidade de seguro |
| **PagamentoService** | LocacaoService | Consulta de Dados | Recupera dados da locação para incluir em comprovante; notifica sobre mudanças de status |
| **ProdutoService** | — | Nenhuma | Não depende de outros serviços |
 
---
 
### 8.2 Diagrama de Dependências
 
```mermaid
flowchart TD
 
classDef servico fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000,rx:5px,ry:5px;
 
C_Produto["ProdutoService<br>(Entidade)"]:::servico
C_Locacao["LocacaoService<br>(Tarefa)"]:::servico
C_Seguro["SeguroService<br>(Entidade)"]:::servico
C_Pagamento["PagamentoService<br>(Tarefa)"]:::servico
 
C_Locacao -. "requer consultarProduto()<br>requer verificarDisponibilidade()" .-> C_Produto
C_Locacao -. "requer vincularSeguro()<br>requer listarSeguros()" .-> C_Seguro
C_Locacao -. "notifica status<br>aguardando pagamento" .-> C_Pagamento
 
C_Seguro -. "requer obterTipoProduto()" .-> C_Produto
 
C_Pagamento -. "consulta dados da locação<br>notifica confirmação" .-> C_Locacao
```
 
---
 
## 9. Fluxo do Processo de Negócio
 
O diagrama a seguir ilustra como os serviços interagem durante o processo "Realizar Locação":
 
```mermaid
flowchart LR
 
U["👤 Usuário"]
P["ProdutoService"]
L["LocacaoService"]
S["SeguroService"]
PA["PagamentoService"]
 
U -->|1. Seleciona produto| P
P -->|2. Retorna dados| U
U -->|3. Informa prazo| L
L -->|4. Valida prazo| L
L -->|5. Verifica disponibilidade| P
P -->|6. Retorna disponibilidade| L
L -->|7. Inicia locação (rascunho)| L
U -->|8. Seleciona seguro| S
S -->|9. Valida compatibilidade| P
S -->|10. Calcula prêmio| S
S -->|11. Vincula seguro| L
U -->|12. Registra locação| L
L -->|13. Registra e aguarda pagamento| L
U -->|14. Fornece dados pagamento| PA
PA -->|15. Processa com gateway| PA
PA -->|16. Confirma pagamento| L
L -->|17. Atualiza status para PAGA| L
PA -->|18. Gera comprovante| PA
PA -->|19. Envia comprovante| U
```
 
---
 
## 10. Boas Práticas de Agrupamento e Nomenclatura
 
### 10.1 Agrupamento por Entidade e Contexto
 
✅ Operações foram agrupadas por **entidades do domínio** (Produto, Seguro, Pagamento) e por **processo de negócio** (Locação como orquestração)  
✅ Serviços mantêm **alta coesão** (responsabilidades próximas) e **baixo acoplamento** (menos dependências)  
✅ Evita-se dispersão de responsabilidades entre múltiplos serviços  
✅ Facilita evolução e manutenção independente de cada serviço  
✅ Permite reutilização em novos contextos (ex: PagamentoService em outras transações)
 
### 10.2 Nomenclatura
 
✅ Serviços nomeados com sufixo **Service** (`ProdutoService`, `LocacaoService`, `SeguroService`, `PagamentoService`)  
✅ Operações nomeadas com padrão **verbo no infinitivo + objeto** (`consultarProduto`, `verificarDisponibilidade`, `processarPagamento`)  
✅ Nomes descritivos em português, alinhados com o domínio do negócio  
✅ Parâmetros e retornos com tipos claramente identificados  
✅ Evita-se nomear operação como ação do usuário ("selecionar produto"); em vez disso, nomeia-se a ação do **sistema** ("consultar produto", "iniciar locação")
 
### 10.3 Separação de Responsabilidades
 
✅ Cada serviço responsável por uma entidade ou contexto bem definido  
✅ Serviços de entidade encapsulam regras de negócio específicas  
✅ Serviços de tarefa (orquestrador) coordenam múltiplos serviços  
✅ Facilita testes, reutilização e evolução do sistema  
✅ Mudanças em um serviço não cascateiam desnecessariamente para outros
 
### 10.4 Integração e Coordenação
 
✅ PagamentoService completamente integrado ao fluxo de LocacaoService  
✅ Notificações bidirecionais entre serviços (orquestração)  
✅ Operações são **idempotentes** quando possível (segurança em retentativas)  
✅ Erros tratados de forma centralizada e propagados adequadamente
 
---
 
## 11. Princípios da Orientação a Serviços
 
Os serviços foram projetados seguindo os **10 princípios da Orientação a Serviços**:
 
| Princípio | Aplicação no LocaFácil |
|:---|:---|
| **1. Contratos Padronizados** | Cada serviço possui interfaces bem definidas com esquemas de mensagens claros (entrada/saída tipadas) |
| **2. Reusabilidade** | Serviços genéricos: ProdutoService pode ser reutilizado em buscas, relatórios, etc.; PagamentoService em outros processos |
| **3. Granularidade** | Serviços com granularidade adequada: `consultarProduto()` é específico; `processarPagamento()` é completo mas bem definido |
| **4. Autonomia** | Cada serviço mantém controle sobre sua lógica; LocacaoService não necessita conhecer detalhes internos de ProdutoService |
| **5. Abstração** | Consumidores interagem apenas com interfaces públicas; detalhes internos (como validações) estão ocultos |
| **6. Baixo Acoplamento** | Dependências explícitas e mínimas; mudanças em ProdutoService não quebram LocacaoService se contrato se mantém |
| **7. Visibilidade** | Documentação clara e interfaces bem publicadas; serviços facilmente descobertos via contrato |
| **8. Capacidade de Composição** | Serviços combinam-se: LocacaoService compõe Produto + Seguro + Pagamento para realizar locação |
| **9. Independência de Estado** | Serviços são stateless ou mantêm próprio estado; interações previsíveis e confiáveis |
| **10. Interoperabilidade** | Serviços usam padrões abertos (REST/HTTP, JSON); funcionam em diferentes plataformas e linguagens |
 
---
 
## 12. Contrato de Serviço - Estrutura Consolidada
 
Cada serviço expõe um **contrato** que inclui:
 
| Componente do Contrato | Descrição |
|:---|:---|
| **Esquemas de Mensagens** | Estrutura de dados de entrada e saída (ex: `Produto`, `DadosPagamento`) |
| **Interface de Serviço** | Operações disponíveis com assinatura (ex: `consultarProduto(idProduto: String): Produto`) |
| **Políticas** | Regras de acesso: autenticação (OAuth 2.0, Token), autorização (RBAC), criptografia (HTTPS), limites |
| **SLA** | Acordo de nível de serviço: disponibilidade (ex: 98%), tempo de resposta (ex: 2s), taxa de sucesso (ex: 98%), capacidade (ex: 500 req/min) |
| **Realização** | Implementação interna: lógica de negócio, acesso a dados, integrações, orquestração |
 
---
 
## 13. Próximas Etapas da Fase de Design
 
1. **Especificação de Contrato de Serviços**
   - Definir esquemas de mensagens em XML Schema ou JSON Schema
   - Descrever interfaces em WSDL (SOAP) ou OpenAPI/Swagger (REST)
   - Documentar políticas detalhadas de acesso e autenticação
2. **Definição de Realização de Serviços**
   - Criar diagramas de classe para cada serviço
   - Especificar componentes internos (controladores, DAO, adaptadores)
   - Documentar fluxos de execução (diagramas de sequência)
3. **Especificação de SLA e Monitoramento**
   - Definir métricas de disponibilidade e desempenho
   - Estabelecer alertas e procedimentos de escalação
   - Documentar capacidade de processamento e throughput
4. **Plano de Construção**
   - Priorizar serviços para implementação (sugestão: Produto → Locação → Seguro → Pagamento)
   - Definir tecnologias e frameworks
   - Criar plano de testes (unitários, integração, carga)
---
 
## 14. Conclusão
 
A análise de serviços para o processo **"Realizar Locação"** do sistema **LocaFácil** identificou **15 operações candidatas**, agrupadas em **4 serviços principais**, seguindo as boas práticas de **Engenharia de Software Baseada em Componentes (ESBC)**.
 
O design dos serviços apresenta:
 
- ✅ **Alta Coesão:** Cada serviço agrupa operações relacionadas à mesma entidade ou contexto
- ✅ **Baixo Acoplamento:** Dependências claras e bem definidas entre serviços
- ✅ **Responsabilidades Bem Definidas:** Cada serviço possui objetivo claro e operações específicas
- ✅ **Facilidade de Manutenção:** Alterações em um serviço não afetam os demais (isolamento)
- ✅ **Reutilização:** Serviços podem ser integrados em outros contextos do sistema
- ✅ **Escalabilidade:** Serviços podem ser desenvolvidos, testados e deployados independentemente
- ✅ **Integração Clara:** Fluxo de negócio bem definido com orquestração entre serviços
Esta arquitetura fornece uma base sólida para a implementação das funcionalidades do sistema, facilitando a evolução contínua e a incorporação de novos requisitos.
 
---
 
## 📄 Documentos Relacionados
 
- **[Modelagem de Processo](./Modelagem-de-Processo-e-Especificação-de-Requisitos)** - Diagrama BPMN e requisitos funcionais
- **[Diagramas de Componentes](./Diagramas-de-Componentes)** - Arquitetura de componentes e interfaces
- **[Design de Serviços](./TPM_ESOS_Design_Serviços)** - Especificações técnicas de contrato e realização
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
**Fase:** Análise de Serviços (Fase 2 da Metodologia ESOS)
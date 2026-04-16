# Design de Serviços - LocaFácil
 
## Fase de Design em Engenharia de Software Orientada a Serviços
 
---
 
## 1. Contrato de Serviço: ProdutoService
 
### 1.1 Objetivo do Serviço
 
| Campo | Descrição |
|:---|:---|
| **Serviço** | ProdutoService |
| **Tipo** | Serviço de Entidade |
| **Objetivo** | Gerenciar o catálogo de produtos (automóveis e eletrônicos) disponíveis para locação, incluindo consulta, verificação de disponibilidade e identificação de tipo/categoria. |
| **Responsabilidade** | Encapsular todas as operações relacionadas à entidade Produto, mantendo integridade dos dados e validações de disponibilidade. |
 
---
 
### 1.2 Esquemas de Mensagens
 
#### Mensagem: Produto
 
```
<<Mensagem>>
Produto
- idProduto: String (UUID)
- nome: String
- descricao: String
- categoria: String (enum: "Automóvel", "Eletrônico")
- precoDiario: Decimal
- status: String (enum: "ATIVO", "INATIVO", "DESCONTINUADO")
- dataRegistro: Date
- imagemUrl: String
```
 
#### Mensagem: Disponibilidade
 
```
<<Mensagem>>
Disponibilidade
- disponivel: Boolean
- motivo: String (opcional)
- proximaDisponibilidade: Date (opcional)
```
 
#### Mensagem: TipoProduto
 
```
<<Mensagem>>
TipoProduto
- tipo: String (enum: "Automóvel", "Eletrônico")
- descricao: String
```
 
#### Mensagem: RequisicaoDisponibilidade
 
```
<<Mensagem>>
RequisicaoDisponibilidade
- idProduto: String (UUID)
- dataInicio: Date
- dataFim: Date
```
 
#### Mensagem: ErroServico
 
```
<<Mensagem>>
ErroServico
- codigo: String
- mensagem: String
- detalhes: String (opcional)
- timestamp: DateTime
```
 
---
 
### 1.3 Interface do Serviço
 
```
<<Interface>>
ProdutoService
 
+ consultarProduto(idProduto: String): Produto
+ verificarDisponibilidadeProduto(idProduto: String, dataInicio: Date, dataFim: Date): Disponibilidade
+ obterTipoProduto(idProduto: String): TipoProduto
+ listarProdutosAtivos(): List<Produto>
+ listarProdutosPorCategoria(categoria: String): List<Produto>
```
 
#### Detalhamento de Operações
 
| Operação | Parâmetros de Entrada | Dados de Saída | Descrição |
|:---|:---|:---|:---|
| **consultarProduto** | `idProduto: String` | `Produto` | Retorna os dados completos de um produto específico. |
| **verificarDisponibilidadeProduto** | `idProduto: String`<br>`dataInicio: Date`<br>`dataFim: Date` | `Disponibilidade` | Verifica se um produto está disponível para um período específico. |
| **obterTipoProduto** | `idProduto: String` | `TipoProduto` | Identifica e retorna o tipo/categoria de um produto. |
| **listarProdutosAtivos** | Nenhum | `List<Produto>` | Retorna a lista de todos os produtos ativos no sistema. |
| **listarProdutosPorCategoria** | `categoria: String` | `List<Produto>` | Retorna produtos filtrados por categoria. |
 
---
 
### 1.4 Políticas de Serviço
 
| Política | Descrição |
|:---|:---|
| **Autenticação** | OAuth 2.0 com Token JWT obrigatório para todas as operações. |
| **Autorização (RBAC)** | - **CLIENTE**: consultar produtos, verificar disponibilidade<br>- **ATENDENTE**: todas as operações de leitura<br>- **ADMINISTRADOR**: leitura e gerenciamento de catálogo |
| **Criptografia** | HTTPS obrigatório (TLS 1.2+) para todas as requisições. |
| **Rate Limiting** | 1000 requisições por minuto por cliente. |
| **Validação de Entrada** | Todos os IDs devem estar em formato UUID válido; datas em ISO 8601. |
| **Timeout** | 30 segundos para timeout de conexão. |
| **Cache** | Dados de produto podem ser cacheados por até 1 hora. |
 
---
 
### 1.5 SLA (Service Level Agreement)
 
| Métrica | Especificação |
|:---|:---|
| **Disponibilidade** | 99,5% em operação contínua |
| **Tempo de Resposta** | Até 500ms (p95); até 1s (p99) |
| **Taxa de Sucesso** | 99% das requisições bem-sucedidas |
| **Capacidade de Processamento** | 1000 requisições por minuto |
| **Recuperação de Falhas** | Retry automático com backoff exponencial (máx. 3 tentativas) |
| **Suporte Técnico** | Horário comercial (8h–18h, seg–sex) |
| **SLA Window** | Medições de segunda a sexta, 8h às 18h |
| **Penalidade** | Redução de 10% do custo por cada 1% abaixo da disponibilidade garantida |
 
---
 
### 1.6 Realização de Serviço
 
```
<<Interface>>
ProdutoService
 
+ consultarProduto(idProduto: String): Produto
+ verificarDisponibilidadeProduto(idProduto: String, dataInicio: Date, dataFim: Date): Disponibilidade
+ obterTipoProduto(idProduto: String): TipoProduto
↑
Implementação (Realização)
 
ProdutoServiceImpl
- produtoRepository: ProdutoRepository
- logService: LogService
 
+ consultarProduto(idProduto: String): Produto
+ verificarDisponibilidadeProduto(idProduto: String, dataInicio: Date, dataFim: Date): Disponibilidade
+ obterTipoProduto(idProduto: String): TipoProduto
↓
Acesso a Dados
 
<<Repository>>
ProdutoRepository
+ findById(idProduto: String): Produto
+ findByCategoria(categoria: String): List<Produto>
+ findAll(): List<Produto>
```
 
---
 
## 2. Contrato de Serviço: LocacaoService
 
### 2.1 Objetivo do Serviço
 
| Campo | Descrição |
|:---|:---|
| **Serviço** | LocacaoService |
| **Tipo** | Serviço de Tarefa (Orquestrador) |
| **Objetivo** | Orquestrar o processo de locação, coordenando validação de prazos, verificação de disponibilidade de produtos e registro da locação com status apropriado. |
| **Responsabilidade** | Coordenar chamadas a ProdutoService e SeguroService; gerenciar transições de estado; persistir locações no banco de dados. |
 
---
 
### 2.2 Esquemas de Mensagens
 
#### Mensagem: Locacao
 
```
<<Mensagem>>
Locacao
- idLocacao: String (UUID)
- idUsuario: String (UUID)
- idProduto: String (UUID)
- dataInicio: Date
- dataFim: Date
- diasLocacao: Integer
- valorParcial: Decimal
- idSeguro: String (UUID, opcional)
- valorSeguro: Decimal (opcional)
- valorTotal: Decimal
- status: String (enum: "EM_PREENCHIMENTO", "AGUARDANDO_PAGAMENTO", "PAGA", "ATIVA", "ENCERRADA")
- dataRegistro: DateTime
- dataAtualizacao: DateTime
```
 
#### Mensagem: PrazoLocacao
 
```
<<Mensagem>>
PrazoLocacao
- dataInicio: Date
- dataFim: Date
- diasLocacao: Integer
- valido: Boolean
```
 
#### Mensagem: RequisicaoLocacao
 
```
<<Mensagem>>
RequisicaoLocacao
- idUsuario: String (UUID)
- idProduto: String (UUID)
- dataInicio: Date
- dataFim: Date
```
 
#### Mensagem: RegistroLocacao
 
```
<<Mensagem>>
RegistroLocacao
- idLocacao: String (UUID)
```
 
---
 
### 2.3 Interface do Serviço
 
```
<<Interface>>
LocacaoService
 
+ validarPrazoLocacao(dataInicio: Date, dataFim: Date): PrazoLocacao
+ iniciarLocacao(idUsuario: String, idProduto: String, dataInicio: Date, dataFim: Date): Locacao
+ registrarLocacao(idLocacao: String): Locacao
+ consultarLocacao(idLocacao: String): Locacao
+ listarLocacoesUsuario(idUsuario: String): List<Locacao>
+ cancelarLocacao(idLocacao: String): Boolean
```
 
#### Detalhamento de Operações
 
| Operação | Parâmetros de Entrada | Dados de Saída | Descrição |
|:---|:---|:---|:---|
| **validarPrazoLocacao** | `dataInicio: Date`<br>`dataFim: Date` | `PrazoLocacao` | Valida regras do prazo solicitado para locação. |
| **iniciarLocacao** | `idUsuario: String`<br>`idProduto: String`<br>`dataInicio: Date`<br>`dataFim: Date` | `Locacao` | Inicia uma locação (rascunho) após validações. |
| **registrarLocacao** | `idLocacao: String` | `Locacao` | Finaliza e registra uma locação com status "AGUARDANDO_PAGAMENTO". |
| **consultarLocacao** | `idLocacao: String` | `Locacao` | Retorna os dados de uma locação específica. |
| **listarLocacoesUsuario** | `idUsuario: String` | `List<Locacao>` | Retorna todas as locações de um usuário. |
| **cancelarLocacao** | `idLocacao: String` | `Boolean` | Cancela uma locação se estiver em status permitido. |
 
---
 
### 2.4 Políticas de Serviço
 
| Política | Descrição |
|:---|:---|
| **Autenticação** | OAuth 2.0 com Token JWT obrigatório. Identidade do usuário deve estar validada. |
| **Autorização (RBAC)** | - **CLIENTE**: iniciar, consultar e cancelar suas próprias locações<br>- **ATENDENTE**: todas as operações, porém não pode cancelar locações pagas<br>- **ADMINISTRADOR**: acesso completo a todas as operações |
| **Criptografia** | HTTPS obrigatório (TLS 1.2+). Dados sensíveis devem ser criptografados em repouso. |
| **Rate Limiting** | 500 requisições por minuto por cliente. |
| **Validação de Entrada** | Datas devem estar em ISO 8601; dataInicio não pode ser no passado; dataFim > dataInicio. |
| **Transação** | Todas as operações são transacionais. Em caso de falha, rollback automático. |
| **Auditoria** | Todas as operações são registradas com timestamp, usuário e tipo de operação. |
| **Timeout** | 45 segundos para timeout de operação. |
 
---
 
### 2.5 SLA (Service Level Agreement)
 
| Métrica | Especificação |
|:---|:---|
| **Disponibilidade** | 99,0% em operação contínua |
| **Tempo de Resposta** | Até 800ms (p95); até 2s (p99) |
| **Taxa de Sucesso** | 98% das requisições bem-sucedidas |
| **Capacidade de Processamento** | 500 requisições por minuto |
| **Recuperação de Falhas** | Retry automático com backoff exponencial (máx. 2 tentativas) |
| **Consistência de Dados** | Garantia de consistência eventual em até 5 segundos |
| **Suporte Técnico** | Horário comercial (8h–18h, seg–sex) |
| **Compensação por Falha** | Em caso de perda de dados, restauração automática do último backup |
| **SLA Window** | 24h por dia, 7 dias por semana |
 
---
 
### 2.6 Realização de Serviço
 
```
<<Interface>>
LocacaoService
 
+ validarPrazoLocacao(dataInicio: Date, dataFim: Date): PrazoLocacao
+ iniciarLocacao(idUsuario: String, idProduto: String, dataInicio: Date, dataFim: Date): Locacao
+ registrarLocacao(idLocacao: String): Locacao
↑
Implementação (Realização)
 
LocacaoServiceImpl
- locacaoRepository: LocacaoRepository
- produtoService: ProdutoService
- seguroService: SeguroService
- usuarioService: UsuarioService
- logService: LogService
 
+ validarPrazoLocacao(dataInicio: Date, dataFim: Date): PrazoLocacao
+ iniciarLocacao(idUsuario: String, idProduto: String, dataInicio: Date, dataFim: Date): Locacao
+ registrarLocacao(idLocacao: String): Locacao
↓
Dependências
 
Uses: ProdutoService (verificar disponibilidade)
Uses: SeguroService (calcular seguro)
Uses: UsuarioService (validar usuário)
```
 
---
 
## 3. Contrato de Serviço: SeguroService
 
### 3.1 Objetivo do Serviço
 
| Campo | Descrição |
|:---|:---|
| **Serviço** | SeguroService |
| **Tipo** | Serviço de Entidade |
| **Objetivo** | Gerenciar modalidades de seguro para produtos de locação e sua associação com locações, mantendo cálculos de prêmios e cobertura. |
| **Responsabilidade** | Encapsular regras de seguro; calcular prêmios com precisão; validar compatibilidade entre seguro e produto. |
 
---
 
### 3.2 Esquemas de Mensagens
 
#### Mensagem: Seguro
 
```
<<Mensagem>>
Seguro
- idSeguro: String (UUID)
- nome: String
- descricao: String
- cobertura: String
- premioDiario: Decimal
- tipoProduto: String (enum: "Automóvel", "Eletrônico")
- limiteCobertura: Decimal
- status: String (enum: "ATIVO", "INATIVO")
- dataRegistro: Date
```
 
#### Mensagem: CalculoSeguro
 
```
<<Mensagem>>
CalculoSeguro
- idSeguro: String (UUID)
- diasLocacao: Integer
- premioDiario: Decimal
- premioTotal: Decimal
```
 
#### Mensagem: VinculoSeguro
 
```
<<Mensagem>>
VinculoSeguro
- idLocacao: String (UUID)
- idSeguro: String (UUID)
- premioTotal: Decimal
- valorTotalLocacao: Decimal
```
 
#### Mensagem: ListaSeguros
 
```
<<Mensagem>>
ListaSeguros
- tipoProduto: String (enum: "Automóvel", "Eletrônico")
- seguros: List<Seguro>
```
 
---
 
### 3.3 Interface do Serviço
 
```
<<Interface>>
SeguroService
 
+ listarSegurosDisponiveis(tipoProduto: String): List<Seguro>
+ obterSeguro(idSeguro: String): Seguro
+ vincularSeguroNaLocacao(idLocacao: String, idSeguro: String): VinculoSeguro
+ calcularSeguroLocacao(idSeguro: String, diasLocacao: Integer): CalculoSeguro
+ listarSegurosAtivos(): List<Seguro>
```
 
#### Detalhamento de Operações
 
| Operação | Parâmetros de Entrada | Dados de Saída | Descrição |
|:---|:---|:---|:---|
| **listarSegurosDisponiveis** | `tipoProduto: String` | `List<Seguro>` | Lista opções de seguro compatíveis com tipo de produto. |
| **obterSeguro** | `idSeguro: String` | `Seguro` | Retorna dados completos de um seguro específico. |
| **vincularSeguroNaLocacao** | `idLocacao: String`<br>`idSeguro: String` | `VinculoSeguro` | Associa seguro à locação e retorna prêmio calculado. |
| **calcularSeguroLocacao** | `idSeguro: String`<br>`diasLocacao: Integer` | `CalculoSeguro` | Calcula prêmio total do seguro para o período. |
| **listarSegurosAtivos** | Nenhum | `List<Seguro>` | Retorna lista de todos os seguros ativos. |
 
---
 
### 3.4 Políticas de Serviço
 
| Política | Descrição |
|:---|:---|
| **Autenticação** | OAuth 2.0 com Token JWT obrigatório. |
| **Autorização (RBAC)** | - **CLIENTE**: listar e visualizar seguros disponíveis<br>- **ATENDENTE**: leitura completa de dados de seguro<br>- **ADMINISTRADOR**: leitura e gerenciamento de seguros |
| **Criptografia** | HTTPS obrigatório (TLS 1.2+). |
| **Rate Limiting** | 800 requisições por minuto por cliente. |
| **Validação de Entrada** | diasLocacao deve ser >= 1; tipoProduto deve ser válido. |
| **Precisão Decimal** | Cálculos de prêmio com precisão de 2 casas decimais (arredondamento bancário). |
| **Cache** | Dados de seguros cacheados por até 2 horas. |
| **Timeout** | 25 segundos para timeout de operação. |
 
---
 
### 3.5 SLA (Service Level Agreement)
 
| Métrica | Especificação |
|:---|:---|
| **Disponibilidade** | 99,5% em operação contínua |
| **Tempo de Resposta** | Até 400ms (p95); até 900ms (p99) |
| **Taxa de Sucesso** | 99% das requisições bem-sucedidas |
| **Capacidade de Processamento** | 800 requisições por minuto |
| **Precisão Numérica** | Garantia de precisão em cálculos de prêmio (2 casas decimais) |
| **Recuperação de Falhas** | Retry automático (máx. 3 tentativas) |
| **Suporte Técnico** | Horário comercial (8h–18h, seg–sex) |
| **SLA Window** | Medições de segunda a sexta, 8h às 18h |
 
---
 
### 3.6 Realização de Serviço
 
```
<<Interface>>
SeguroService
 
+ listarSegurosDisponiveis(tipoProduto: String): List<Seguro>
+ vincularSeguroNaLocacao(idLocacao: String, idSeguro: String): VinculoSeguro
+ calcularSeguroLocacao(idSeguro: String, diasLocacao: Integer): CalculoSeguro
↑
Implementação (Realização)
 
SeguroServiceImpl
- seguroRepository: SeguroRepository
- locacaoRepository: LocacaoRepository
- produtoService: ProdutoService
 
+ listarSegurosDisponiveis(tipoProduto: String): List<Seguro>
+ vincularSeguroNaLocacao(idLocacao: String, idSeguro: String): VinculoSeguro
+ calcularSeguroLocacao(idSeguro: String, diasLocacao: Integer): CalculoSeguro
↓
Acesso a Dados
 
<<Repository>>
SeguroRepository
+ findByTipoProduto(tipoProduto: String): List<Seguro>
+ findById(idSeguro: String): Seguro
+ findAllAtivos(): List<Seguro>
```
 
---
 
## 4. Contrato de Serviço: PagamentoService
 
### 4.1 Objetivo do Serviço
 
| Campo | Descrição |
|:---|:---|
| **Serviço** | PagamentoService |
| **Tipo** | Serviço de Integração (Externo) |
| **Objetivo** | Gerenciar transações financeiras e comunicação com gateway de pagamento, processando e confirmando pagamentos de locações. |
| **Responsabilidade** | Coordenar com gateway externo (ex.: Stripe, PayPal); atualizar status de locação; manter registro de transações. |
 
---
 
### 4.2 Esquemas de Mensagens
 
#### Mensagem: Pagamento
 
```
<<Mensagem>>
Pagamento
- idPagamento: String (UUID)
- idLocacao: String (UUID)
- valorPagamento: Decimal
- metodoPagamento: String (enum: "CREDITO", "DEBITO", "PIX", "BOLETO")
- status: String (enum: "PENDENTE", "PROCESSANDO", "APROVADO", "RECUSADO", "REEMBOLSADO")
- dataProcessamento: DateTime
- dataAprovacao: DateTime (opcional)
- numeroTransacao: String
- descricaoRecusa: String (opcional)
```
 
#### Mensagem: DadosPagamento
 
```
<<Mensagem>>
DadosPagamento
- metodoPagamento: String (enum: "CREDITO", "DEBITO", "PIX", "BOLETO")
- numeroParcelas: Integer (opcional, para cartão crédito)
- dados: Object (estrutura varia conforme método)
```
 
#### Mensagem: ConfirmacaoPagamento
 
```
<<Mensagem>>
ConfirmacaoPagamento
- idPagamento: String (UUID)
- statusPagamento: String (enum: "APROVADO", "RECUSADO", "PENDENTE")
- numeroTransacao: String
- dataAprovacao: DateTime
```
 
#### Mensagem: RequisicaoPagamento
 
```
<<Mensagem>>
RequisicaoPagamento
- idLocacao: String (UUID)
- valorPagamento: Decimal
- dadosPagamento: DadosPagamento
```
 
#### Mensagem: ComprovanteReembolso
 
```
<<Mensagem>>
ComprovanteReembolso
- idPagamentoOriginal: String (UUID)
- idReembolso: String (UUID)
- valorReembolso: Decimal
- dataReembolso: DateTime
- statusReembolso: String (enum: "PROCESSANDO", "APROVADO", "FALHOU")
```
 
---
 
### 4.3 Interface do Serviço
 
```
<<Interface>>
PagamentoService
 
+ processarPagamento(idLocacao: String, dadosPagamento: DadosPagamento): Pagamento
+ confirmarPagamento(idPagamento: String): ConfirmacaoPagamento
+ consultarStatusPagamento(idPagamento: String): Pagamento
+ solicitarReembolso(idPagamento: String): ComprovanteReembolso
+ listarPagamentosLocacao(idLocacao: String): List<Pagamento>
```
 
#### Detalhamento de Operações
 
| Operação | Parâmetros de Entrada | Dados de Saída | Descrição |
|:---|:---|:---|:---|
| **processarPagamento** | `idLocacao: String`<br>`dadosPagamento: DadosPagamento` | `Pagamento` | Envia requisição de pagamento ao gateway. |
| **confirmarPagamento** | `idPagamento: String` | `ConfirmacaoPagamento` | Recebe e processa confirmação de pagamento aprovado. |
| **consultarStatusPagamento** | `idPagamento: String` | `Pagamento` | Consulta status atual de um pagamento. |
| **solicitarReembolso** | `idPagamento: String` | `ComprovanteReembolso` | Solicita reembolso para pagamento aprovado. |
| **listarPagamentosLocacao** | `idLocacao: String` | `List<Pagamento>` | Retorna histórico de pagamentos de uma locação. |
 
---
 
### 4.4 Políticas de Serviço
 
| Política | Descrição |
|:---|:---|
| **Autenticação** | OAuth 2.0 com Token JWT + API Key de gateway obrigatório. Comunicação server-to-server apenas. |
| **Autorização (RBAC)** | - **CLIENTE**: consultar status de seus próprios pagamentos<br>- **ATENDENTE**: processar pagamentos, consultar, solicitar reembolso<br>- **ADMINISTRADOR**: acesso completo + configuração de gateway |
| **Criptografia** | HTTPS obrigatório (TLS 1.3+). Criptografia de dados sensíveis (cartão) usando PCI DSS nível 1. |
| **PCI DSS** | Conformidade completa com PCI Data Security Standard. Dados de cartão **nunca** armazenados em servidor próprio. |
| **Rate Limiting** | 200 requisições por minuto por gateway (limite conservador para transações). |
| **Validação de Entrada** | Validação de CPF, valor > 0, método de pagamento válido. |
| **Idempotência** | Requisições de pagamento são idempotentes usando idempotency-key. |
| **Timeout** | 60 segundos para timeout de operação (timeout maior para gateway externo). |
| **Notificação** | Webhooks do gateway processados de forma assíncrona com fila de retentativas. |
 
---
 
### 4.5 SLA (Service Level Agreement)
 
| Métrica | Especificação |
|:---|:---|
| **Disponibilidade** | 99,9% em operação contínua (excetuando indisponibilidade do gateway externo) |
| **Tempo de Resposta** | Até 2s (p95); até 5s (p99) — tempo para resposta do gateway pode variar |
| **Taxa de Sucesso** | 98% das requisições processadas com sucesso (inclui recusas legítimas) |
| **Capacidade de Processamento** | 200 transações por minuto |
| **Processamento de Webhook** | Entrega garantida em até 30 segundos com retentativas exponenciais |
| **Recuperação de Falhas** | Fila de retry automática com até 5 tentativas em caso de falha temporária |
| **Segurança de Dados** | Conformidade PCI DSS nível 1; criptografia end-to-end |
| **Suporte Técnico** | 24/7 para questões críticas de pagamento; horário comercial para suporte padrão |
| **Reembolso** | Processamento em até 5 dias úteis (conforme gateway) |
| **SLA Window** | 24h por dia, 7 dias por semana |
| **Penalidade** | Redução de 5% do custo por cada 1% abaixo da disponibilidade garantida |
 
---
 
### 4.6 Realização de Serviço
 
```
<<Interface>>
PagamentoService
 
+ processarPagamento(idLocacao: String, dadosPagamento: DadosPagamento): Pagamento
+ confirmarPagamento(idPagamento: String): ConfirmacaoPagamento
+ consultarStatusPagamento(idPagamento: String): Pagamento
↑
Implementação (Realização)
 
PagamentoServiceImpl
- pagamentoRepository: PagamentoRepository
- locacaoService: LocacaoService
- gatewayAdapter: GatewayPagamentoAdapter
- auditService: AuditService
- notificacaoService: NotificacaoService
 
+ processarPagamento(idLocacao: String, dadosPagamento: DadosPagamento): Pagamento
+ confirmarPagamento(idPagamento: String): ConfirmacaoPagamento
+ consultarStatusPagamento(idPagamento: String): Pagamento
↓
Integrações
 
Uses: LocacaoService (consultar/atualizar locação)
Uses: GatewayPagamentoAdapter (Stripe/PayPal)
Uses: AuditService (registrar transações)
 
<<Adapter>>
GatewayPagamentoAdapter
+ processarTransacao(dadosPagamento: DadosPagamento): TransacaoGateway
+ consultarTransacao(numeroTransacao: String): StatusTransacao
+ processarReembolso(numeroTransacao: String): StatusReembolso
 
<<ExternalSystem>>
Gateway Pagamento Externo
(Stripe, PayPal, etc)
```
 
---
 
## 5. Matriz de Dependências entre Serviços
 
| Serviço Consumidor | Serviço Fornecedor | Tipo de Dependência | Descrição |
|:---|:---|:---|:---|
| **LocacaoService** | ProdutoService | Consulta e Validação | Requer `consultarProduto()` e `verificarDisponibilidade()` |
| **LocacaoService** | SeguroService | Associação (Opcional) | Requer `vincularSeguro()` quando produto é automóvel |
| **LocacaoService** | PagamentoService | Orquestração | Coordena fluxo de pagamento após registro |
| **SeguroService** | ProdutoService | Validação (Opcional) | Requer `obterTipoProduto()` para validar compatibilidade |
| **PagamentoService** | LocacaoService | Consulta e Atualização | Requer dados de locação e atualiza status |
 
---
 
## 6. Diagrama de Sequência: Fluxo de Realizar Locação
 
```
Usuário → LocacaoService: iniciarLocacao(idProduto, dataInicio, dataFim)
LocacaoService → ProdutoService: consultarProduto(idProduto)
ProdutoService → LocacaoService: Produto
LocacaoService → ProdutoService: verificarDisponibilidade(idProduto, dataInicio, dataFim)
ProdutoService → LocacaoService: Disponibilidade
LocacaoService → SeguroService: listarSegurosDisponiveis(tipoProduto)
SeguroService → LocacaoService: List<Seguro>
LocacaoService → LocacaoService: registrarLocacao(idLocacao)
LocacaoService → Usuário: Locacao (status: AGUARDANDO_PAGAMENTO)
Usuário → PagamentoService: processarPagamento(idLocacao, dadosPagamento)
PagamentoService → PagamentoService: processarTransacao(gatewayAdapter)
PagamentoService → PagamentoService: confirmarPagamento(idPagamento)
PagamentoService → LocacaoService: atualizar status para PAGA
PagamentoService → Usuário: ConfirmacaoPagamento
```
 
---
 
## 7. Princípios de Orientação a Serviços Aplicados
 
✅ **Contrato Padronizado**: Cada serviço possui interfaces claramente definidas com esquemas de mensagens estruturados.
 
✅ **Reusabilidade**: Serviços são genéricos e podem ser reutilizados em múltiplos contextos (ex.: ProdutoService usado por LocacaoService e relatórios).
 
✅ **Granularidade**: Operações bem definidas com responsabilidades específicas (ex.: `calcularSeguroLocacao()` separado de `vincularSeguroNaLocacao()`).
 
✅ **Autonomia**: Cada serviço opera de forma independente, controlando seus próprios recursos e dados.
 
✅ **Abstração**: Detalhes de implementação (DB, cache) ocultos; consumidores interagem apenas com interfaces.
 
✅ **Baixo Acoplamento**: Dependências mínimas entre serviços; mudanças internas não quebram consumidores.
 
✅ **Visibilidade**: Documentação completa de interfaces, SLAs e políticas; fácil descoberta de serviços.
 
✅ **Capacidade de Composição**: Serviços podem ser combinados (ex.: LocacaoService orquestra Produto + Seguro + Pagamento).
 
✅ **Independência de Estado**: Serviços são stateless ou mantêm seu próprio estado isolado.
 
✅ **Interoperabilidade**: Comunicação via REST/JSON padrão; compatível com múltiplas plataformas.
 
---
 
## 8. Conclusão
 
Este documento define os contratos de serviços da fase de Design para o projeto **LocaFácil**, consolidando a transição da Análise para o Design em uma arquitetura orientada a serviços. Cada serviço possui:
 
- ✅ **Interface clara** com operações bem definidas
- ✅ **Esquemas de mensagens** estruturados
- ✅ **Políticas de segurança** robustas
- ✅ **SLAs mensuráveis** e realistas
- ✅ **Realização técnica** detalhada
Os serviços estão prontos para a fase de **Construção**, onde serão implementados seguindo as especificações técnicas aqui documentadas.
 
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
**Fase:** Design em ESOC (Engenharia de Software Orientada a Componentes)
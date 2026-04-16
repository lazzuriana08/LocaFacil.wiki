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
 
```mermaid
classDiagram
    class Produto {
        String idProduto
        String nome
        String descricao
        String categoria
        Decimal precoDiario
        String status
        Date dataRegistro
        String imagemUrl
    }
    
    class Disponibilidade {
        Boolean disponivel
        String motivo
        Date proximaDisponibilidade
    }
    
    class TipoProduto {
        String tipo
        String descricao
    }
    
    class RequisicaoDisponibilidade {
        String idProduto
        Date dataInicio
        Date dataFim
    }
    
    class ErroServico {
        String codigo
        String mensagem
        String detalhes
        DateTime timestamp
    }
```
 
---
 
### 1.3 Interface do Serviço
 
```mermaid
classDiagram
    class ProdutoService {
        +consultarProduto(idProduto: String) Produto
        +verificarDisponibilidadeProduto(idProduto: String, dataInicio: Date, dataFim: Date) Disponibilidade
        +obterTipoProduto(idProduto: String) TipoProduto
        +listarProdutosAtivos() List~Produto~
        +listarProdutosPorCategoria(categoria: String) List~Produto~
    }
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
 
```mermaid
classDiagram
    class ProdutoService {
        +consultarProduto(idProduto: String) Produto
        +verificarDisponibilidadeProduto(idProduto: String, dataInicio: Date, dataFim: Date) Disponibilidade
        +obterTipoProduto(idProduto: String) TipoProduto
    }
    
    class ProdutoServiceImpl {
        -produtoRepository: ProdutoRepository
        -logService: LogService
        +consultarProduto(idProduto: String) Produto
        +verificarDisponibilidadeProduto(idProduto: String, dataInicio: Date, dataFim: Date) Disponibilidade
        +obterTipoProduto(idProduto: String) TipoProduto
    }
    
    class ProdutoRepository {
        +findById(idProduto: String) Produto
        +findByCategoria(categoria: String) List~Produto~
        +findAll() List~Produto~
    }
    
    ProdutoService <|.. ProdutoServiceImpl
    ProdutoServiceImpl --> ProdutoRepository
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
 
```mermaid
classDiagram
    class Locacao {
        String idLocacao
        String idUsuario
        String idProduto
        Date dataInicio
        Date dataFim
        Integer diasLocacao
        Decimal valorParcial
        String idSeguro
        Decimal valorSeguro
        Decimal valorTotal
        String status
        DateTime dataRegistro
        DateTime dataAtualizacao
    }
    
    class PrazoLocacao {
        Date dataInicio
        Date dataFim
        Integer diasLocacao
        Boolean valido
    }
    
    class RequisicaoLocacao {
        String idUsuario
        String idProduto
        Date dataInicio
        Date dataFim
    }
    
    class RegistroLocacao {
        String idLocacao
    }
```
 
---
 
### 2.3 Interface do Serviço
 
```mermaid
classDiagram
    class LocacaoService {
        +validarPrazoLocacao(dataInicio: Date, dataFim: Date) PrazoLocacao
        +iniciarLocacao(idUsuario: String, idProduto: String, dataInicio: Date, dataFim: Date) Locacao
        +registrarLocacao(idLocacao: String) Locacao
        +consultarLocacao(idLocacao: String) Locacao
        +listarLocacoesUsuario(idUsuario: String) List~Locacao~
        +cancelarLocacao(idLocacao: String) Boolean
    }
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
 
```mermaid
classDiagram
    class LocacaoService {
        +validarPrazoLocacao(dataInicio: Date, dataFim: Date) PrazoLocacao
        +iniciarLocacao(idUsuario: String, idProduto: String, dataInicio: Date, dataFim: Date) Locacao
        +registrarLocacao(idLocacao: String) Locacao
    }
    
    class LocacaoServiceImpl {
        -locacaoRepository: LocacaoRepository
        -produtoService: ProdutoService
        -seguroService: SeguroService
        -usuarioService: UsuarioService
        -logService: LogService
        +validarPrazoLocacao(dataInicio: Date, dataFim: Date) PrazoLocacao
        +iniciarLocacao(idUsuario: String, idProduto: String, dataInicio: Date, dataFim: Date) Locacao
        +registrarLocacao(idLocacao: String) Locacao
    }
    
    class LocacaoRepository {
        +save(locacao: Locacao) Locacao
        +findById(idLocacao: String) Locacao
        +findByUsuario(idUsuario: String) List~Locacao~
    }
    
    class ProdutoService {
        +verificarDisponibilidadeProduto()
    }
    
    class SeguroService {
        +listarSegurosDisponiveis()
    }
    
    LocacaoService <|.. LocacaoServiceImpl
    LocacaoServiceImpl --> LocacaoRepository
    LocacaoServiceImpl --> ProdutoService
    LocacaoServiceImpl --> SeguroService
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
 
```mermaid
classDiagram
    class Seguro {
        String idSeguro
        String nome
        String descricao
        String cobertura
        Decimal premioDiario
        String tipoProduto
        Decimal limiteCobertura
        String status
        Date dataRegistro
    }
    
    class CalculoSeguro {
        String idSeguro
        Integer diasLocacao
        Decimal premioDiario
        Decimal premioTotal
    }
    
    class VinculoSeguro {
        String idLocacao
        String idSeguro
        Decimal premioTotal
        Decimal valorTotalLocacao
    }
    
    class ListaSeguros {
        String tipoProduto
        List seguros
    }
```
 
---
 
### 3.3 Interface do Serviço
 
```mermaid
classDiagram
    class SeguroService {
        +listarSegurosDisponiveis(tipoProduto: String) List~Seguro~
        +obterSeguro(idSeguro: String) Seguro
        +vincularSeguroNaLocacao(idLocacao: String, idSeguro: String) VinculoSeguro
        +calcularSeguroLocacao(idSeguro: String, diasLocacao: Integer) CalculoSeguro
        +listarSegurosAtivos() List~Seguro~
    }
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
 
```mermaid
classDiagram
    class SeguroService {
        +listarSegurosDisponiveis(tipoProduto: String) List~Seguro~
        +vincularSeguroNaLocacao(idLocacao: String, idSeguro: String) VinculoSeguro
        +calcularSeguroLocacao(idSeguro: String, diasLocacao: Integer) CalculoSeguro
    }
    
    class SeguroServiceImpl {
        -seguroRepository: SeguroRepository
        -locacaoRepository: LocacaoRepository
        -produtoService: ProdutoService
        +listarSegurosDisponiveis(tipoProduto: String) List~Seguro~
        +vincularSeguroNaLocacao(idLocacao: String, idSeguro: String) VinculoSeguro
        +calcularSeguroLocacao(idSeguro: String, diasLocacao: Integer) CalculoSeguro
    }
    
    class SeguroRepository {
        +findByTipoProduto(tipoProduto: String) List~Seguro~
        +findById(idSeguro: String) Seguro
        +findAllAtivos() List~Seguro~
    }
    
    class ProdutoService {
        +obterTipoProduto()
    }
    
    SeguroService <|.. SeguroServiceImpl
    SeguroServiceImpl --> SeguroRepository
    SeguroServiceImpl --> ProdutoService
```
 
---
 
 
 
## 5. Matriz de Dependências entre Serviços
 
```mermaid
graph TB
    subgraph "Dependências de Serviços"
        LS["LocacaoService<br/>(Tarefa)"]
        PS["ProdutoService<br/>(Entidade)"]
        SS["SeguroService<br/>(Entidade)"]
    end
    
    LS -->|consultarProduto<br/>verificarDisponibilidadeProduto| PS
    LS -->|listarSegurosDisponiveis<br/>vincularSeguroNaLocacao| SS
    SS -->|obterTipoProduto| PS
    
    style LS fill:#4A90E2
    style PS fill:#50E3C2
    style SS fill:#50E3C2
```
 
**Detalhes das Dependências:**
 
| Serviço Consumidor | Serviço Fornecedor | Tipo de Dependência | Descrição |
|:---|:---|:---|:---|
| **LocacaoService** | ProdutoService | Consulta e Validação | Requer `consultarProduto()` e `verificarDisponibilidadeProduto()` |
| **LocacaoService** | SeguroService | Associação (Opcional) | Requer `listarSegurosDisponiveis()` e `vincularSeguroNaLocacao()` quando produto é automóvel |
| **SeguroService** | ProdutoService | Validação (Opcional) | Requer `obterTipoProduto()` para validar compatibilidade de seguro com tipo de produto |
 
---
 
## 6. Diagrama de Sequência: Fluxo de Realizar Locação
 
```mermaid
sequenceDiagram
    participant Usuário
    participant LocacaoService as LS: Locação
    participant ProdutoService as PS: Produto
    participant SeguroService as SS: Seguro
    
    Usuário->>LocacaoService: iniciarLocacao(idProduto, dataInicio, dataFim)
    
    LocacaoService->>ProdutoService: consultarProduto(idProduto)
    ProdutoService-->>LocacaoService: Produto
    
    LocacaoService->>ProdutoService: verificarDisponibilidadeProduto(...)
    ProdutoService-->>LocacaoService: Disponibilidade
    
    LocacaoService->>SeguroService: listarSegurosDisponiveis(tipoProduto)
    
    SeguroService->>ProdutoService: obterTipoProduto(idProduto)
    ProdutoService-->>SeguroService: TipoProduto
    
    SeguroService-->>LocacaoService: List<Seguro>
    LocacaoService-->>Usuário: Opções de Seguro
    
    Usuário->>LocacaoService: vincularSeguroNaLocacao(idLocacao, idSeguro)
    
    LocacaoService->>SeguroService: vincularSeguroNaLocacao(...)
    
    SeguroService->>SeguroService: calcularSeguroLocacao(...)
    SeguroService-->>LocacaoService: VinculoSeguro
    
    LocacaoService->>LocacaoService: registrarLocacao(idLocacao)
    LocacaoService-->>Usuário: Locacao (AGUARDANDO_PAGAMENTO)
```
 
---
 
## 4. Diagrama de Arquitetura Geral
 
```mermaid
graph TB
    subgraph "Camada de Apresentação"
        UI["Interface do Usuário<br/>(React)"]
    end
    
    subgraph "Camada de Serviços"
        LS["LocacaoService<br/>(Orquestrador)"]
        PS["ProdutoService<br/>(Entidade)"]
        SS["SeguroService<br/>(Entidade)"]
    end
    
    subgraph "Camada de Persistência"
        LDB["Locacao DB"]
        PDB["Produto DB"]
        SDB["Seguro DB"]
    end
    
    UI -->|Inicia/Registra| LS
    
    LS -->|Consulta| PS
    LS -->|Seleciona| SS
    
    PS -->|Valida Tipo| SS
    
    LS --> LDB
    PS --> PDB
    SS --> SDB
    
    style UI fill:#FFD700
    style LS fill:#4A90E2
    style PS fill:#50E3C2
    style SS fill:#50E3C2
    style LDB fill:#E8E8E8
    style PDB fill:#E8E8E8
    style SDB fill:#E8E8E8
```
 
---
 
✅ **Contrato Padronizado**: Cada serviço possui interfaces claramente definidas com esquemas de mensagens estruturados.
 
✅ **Reusabilidade**: Serviços são genéricos e podem ser reutilizados em múltiplos contextos (ex.: ProdutoService usado por LocacaoService e relatórios).
 
✅ **Granularidade**: Operações bem definidas com responsabilidades específicas (ex.: `calcularSeguroLocacao()` separado de `vincularSeguroNaLocacao()`).
 
✅ **Autonomia**: Cada serviço opera de forma independente, controlando seus próprios recursos e dados.
 
✅ **Abstração**: Detalhes de implementação (DB, cache) ocultos; consumidores interagem apenas com interfaces.
 
✅ **Baixo Acoplamento**: Dependências mínimas entre serviços; mudanças internas não quebram consumidores.
 
✅ **Visibilidade**: Documentação completa de interfaces, SLAs e políticas; fácil descoberta de serviços.
 
✅ **Capacidade de Composição**: Serviços podem ser combinados (ex.: LocacaoService orquestra ProdutoService + SeguroService).
 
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
# 1. Diagramas de caso de uso - Locafácil

![Imagem_Casos_de_uso](https://github.com/lazzuriana08/LocaFacil/blob/main/UD_diagramav2.png)

---

# 2. Detalhamento Casos de uso

## Caso de Uso 1: Consultar e Selecionar Produtos

| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Consultar e Selecionar Produtos |
| **Atores** | Usuário |
| **Descrição** | Permite ao usuário visualizar os produtos disponíveis para locação e selecionar um produto para iniciar o processo de locação. |
| **Pré-condições** | O usuário deve estar autenticado no sistema. |
| **Fluxo Principal** | 1. O usuário acessa a área de produtos. <br> 2. O sistema exibe a lista de produtos disponíveis para locação. <br> 3. O usuário visualiza os detalhes dos produtos. <br> 4. O usuário seleciona o produto desejado. |
| **Fluxos Alternativos** | **A. Nenhum produto disponível**: O sistema exibe uma mensagem informando a indisponibilidade de produtos. <br><br> **B. Produto indisponível**: Caso o produto selecionado não esteja disponível, o sistema informa o usuário e retorna à lista de produtos. |
| **Pós-condições** | O produto selecionado fica associado ao processo de locação. |

---

## Caso de Uso 2: Realizar Locação

| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Realizar Locação |
| **Atores** | Usuário |
| **Descrição** | Permite ao usuário realizar a locação de um produto selecionado por um período determinado. Para automóveis, inclui a seleção de seguro. |
| **Pré-condições** | O usuário deve estar autenticado e ter selecionado um produto. |
| **Fluxo Principal** | 1. O usuário informa o prazo de locação. <br> 2. O sistema verifica a disponibilidade do produto. <br> 3. O sistema inicia a locação. <br> 4. O sistema solicita a seleção de seguro, quando aplicável. <br> 5. O sistema registra a locação. |
| **Fluxos Alternativos** | **A. Produto indisponível**: O sistema informa o usuário e encerra o processo de locação. |
| **Pós-condições** | A locação é registrada com status “aguardando pagamento”. |

---

## Caso de Uso 3: Selecionar Seguro (<<include>>)

| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Selecionar Seguro |
| **Atores** | Usuário |
| **Descrição** | Permite ao usuário selecionar um tipo de seguro para automóveis durante o processo de locação. |
| **Pré-condições** | O caso de uso **Realizar Locação** deve estar em execução e o produto selecionado deve ser um automóvel. |
| **Fluxo Principal** | 1. O sistema apresenta as opções de seguro disponíveis. <br> 2. O usuário seleciona a opção desejada. |
| **Fluxos Alternativos** | **A. Não contratar seguro**: Caso permitido, o usuário opta por não contratar seguro. |
| **Pós-condições** | O seguro selecionado é associado à locação. |

---

## Caso de Uso 4: Efetuar Pagamento

| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Efetuar Pagamento |
| **Atores** | Usuário |
| **Descrição** | Permite ao usuário efetuar o pagamento referente à locação realizada. |
| **Pré-condições** | Deve existir uma locação registrada com status “aguardando pagamento”. |
| **Fluxo Principal** | 1. O usuário escolhe o método de pagamento. <br> 2. O usuário informa os dados de pagamento. <br> 3. O sistema envia os dados ao gateway de pagamento. <br> 4. O gateway processa o pagamento. <br> 5. O sistema recebe a confirmação de pagamento aprovado. |
| **Fluxos Alternativos** | **A. Pagamento recusado**: O sistema informa o usuário e solicita um novo método de pagamento. |
| **Pós-condições** | O pagamento é confirmado e a locação tem seu status atualizado para “paga”. |

---

## Caso de Uso 5: Consultar Locações

| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Acompanhar Locações |
| **Atores** | Usuário |
| **Descrição** | Permite ao usuário acompanhe suas locações realizadas, ativas ou finalizadas. |
| **Pré-condições** | O usuário deve estar autenticado no sistema. |
| **Fluxo Principal** | 1. O usuário acessa a área de locações. <br> 2. O sistema exibe a lista de locações associadas ao usuário. |
| **Fluxos Alternativos** | **A. Nenhuma locação encontrada**: O sistema exibe uma mensagem informativa. |
| **Pós-condições** | As locações do usuário são exibidas, sem alteração no estado do sistema. |

---

# 3. Identificação de Interfaces

### `<<interface>> ProdutoService`

Responsável pela gestão e visualização do catálogo de itens disponíveis para locação.

- **visualizarProdutos():** Retorna a lista de produtos disponíveis no sistema.
- **obterDetalhesProduto(idProduto):** Exibe informações técnicas e descritivas de um item.
- **verificarDisponibilidade(idProduto, prazo):** Valida se o item está livre para as datas solicitadas.

### `<<interface>> LocacaoService`

Gerencia o ciclo de vida do contrato de locação e o histórico do cliente.

- **iniciarLocacao(idUsuario, idProduto, prazo):** Inicia o processo de reserva de um item (automóvel/eletrônico).
- **registrarLocacao(dadosLocacao):** Finaliza o registro com o status "aguardando pagamento".
- **consultarHistorico(idUsuario):** Recupera a lista de locações realizadas por um usuário.

### `<<interface>> SeguroService`

Interface especializada para a categoria de automóveis.

- **listarOpcoesSeguro():** Apresenta os tipos de seguros disponíveis para o item selecionado.
- **vincularSeguro(idLocacao, idSeguro):** Associa a modalidade de seguro escolhida a uma locação específica.

### `<<interface>> PagamentoService`

Interface de integração para o processamento financeiro e comunicação com o gateway.

- **processarPagamento(idLocacao, dadosPagamento):** Envia os dados para a operadora financeira.
- **confirmarPagamento(idTransacao):** Recebe a confirmação de sucesso e atualiza o status da locação no sistema.

---

# 4. Modelagem Baseada em Componentes (ESBC)

Este documento detalha a arquitetura do sistema **Locafácil** baseada na **Engenharia de Software Baseada em Componentes (ESBC)**. A modelagem segue as etapas de **identificação de componentes**, **definição de contratos**, **mapeamento de dependências** e **elaboração do diagrama estrutural**.

---

## 4.1. Identificação de Componentes

A partir das interfaces identificadas nos casos de uso, agrupamos as operações que manipulam os mesmos conceitos de negócio em interfaces coesas. Cada interface deve ser realizada por um componente correspondente, que encapsula sua lógica interna e expõe seus serviços.

- **Componente Produto:** Realiza a interface `ProdutoService`. É responsável por gerenciar o catálogo de veículos e equipamentos, detalhando suas características e verificando sua disponibilidade no estoque.
- **Componente Locação:** Realiza a interface `LocacaoService`. Atua como o núcleo operacional do sistema, orquestrando o ciclo de vida do contrato de aluguel e o histórico dos usuários.
- **Componente Seguro:** Realiza a interface `SeguroService`. Isola a lógica de negócios relacionada às apólices, listando as coberturas disponíveis e vinculando-as aos automóveis alugados.
- **Componente Pagamento:** Realiza a interface `PagamentoService`. Gerencia as transações financeiras, comunicando-se com gateways externos e confirmando o recebimento dos valores.

---

## 4.2. Contratos das Operações

Para garantir a confiabilidade na integração, formalizamos as operações definindo suas **pré-condições** (o que deve ser verdadeiro antes da execução) e **pós-condições** (o resultado garantido após a execução).

### Interface `ProdutoService`

- **Operação:** `verificarDisponibilidade(idProduto, prazo)`

**Pré-condições:**
- O `idProduto` não pode ser nulo.
- O `prazo` deve conter uma data de início igual ou superior à data atual.

**Pós-condições:**
- Retorna **verdadeiro** se o item estiver livre no período, ou **falso** caso contrário.

### Interface `LocacaoService`

- **Operação:** `iniciarLocacao(idUsuario, idProduto, prazo)`

**Pré-condições:**
- O `idUsuario` deve corresponder a um cliente validado.
- O produto deve estar previamente validado como disponível para o prazo selecionado.

**Pós-condições:**
- Uma nova locação é gerada com um identificador único.
- O status da locação é definido como `"aguardando pagamento"`.

### Interface `SeguroService`

- **Operação:** `vincularSeguro(idLocacao, idSeguro)`

**Pré-condições:**
- A locação (`idLocacao`) deve estar ativa no sistema.
- O produto atrelado à locação deve pertencer à categoria `"Automóvel"`.

**Pós-condições:**
- O seguro escolhido é associado ao contrato de locação.
- O valor total da locação é recalculado em memória para incluir a taxa do seguro.

### Interface `PagamentoService`

- **Operação:** `processarPagamento(idLocacao, dadosPagamento)`

**Pré-condições:**
- A locação deve existir e possuir o status `"aguardando pagamento"`.
- O valor da cobrança deve ser maior que zero.

**Pós-condições:**
- A transação é registrada no gateway de pagamento.
- Em caso de aprovação, o status da locação é atualizado para `"paga"`.

---

## 4.3. Dependências e Diagramas Individuais

Nesta etapa, conectamos os componentes estabelecendo quais serviços eles **fornecem** e quais serviços eles **requerem** de outros componentes para funcionar corretamente.

### Componente Produto

Este componente é independente em relação aos demais do nosso escopo. Ele apenas fornece a interface `IProdutoService` para ser consumida.

```mermaid
flowchart LR
    classDef componente fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000,rx:5px,ry:5px;
    classDef interface fill:#fff,stroke:#388e3c,stroke-width:2px,color:#000;

    C_Produto["«Componente»<br>Produto"]:::componente
    I_Produto(("IProduto<br>Service")):::interface

    C_Produto --- I_Produto
```

### Componente Seguro

Assim como o Produto, o componente Seguro apenas fornece serviços (interface `ISeguroService`) para que outros componentes possam acioná-lo.

```mermaid
flowchart LR
    classDef componente fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000,rx:5px,ry:5px;
    classDef interface fill:#fff,stroke:#388e3c,stroke-width:2px,color:#000;

    C_Seguro["«Componente»<br>Seguro"]:::componente
    I_Seguro(("ISeguro<br>Service")):::interface

    C_Seguro --- I_Seguro
```

### Componente Locação

O componente Locação é o **orquestrador**. Ele fornece a interface `ILocacaoService`, mas requer acesso ao **Produto** (para checar disponibilidade) e ao **Seguro** (para acoplar apólices aos veículos alugados).

```mermaid
flowchart LR
    classDef componente fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000,rx:5px,ry:5px;
    classDef interface fill:#fff,stroke:#388e3c,stroke-width:2px,color:#000;

    C_Locacao["«Componente»<br>Locação"]:::componente
    I_Locacao(("ILocacao<br>Service")):::interface

    I_Produto(("IProduto<br>Service")):::interface
    I_Seguro(("ISeguro<br>Service")):::interface

    C_Locacao --- I_Locacao
    C_Locacao -. "requer" .-> I_Produto
    C_Locacao -. "requer" .-> I_Seguro
```

### Componente Pagamento

O componente Pagamento fornece a interface `IPagamentoService` para lidar com a transação externa, mas requer o serviço de **Locação** para consultar o valor pendente e para notificar o sistema quando a fatura for quitada.

```mermaid
flowchart LR
    classDef componente fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000,rx:5px,ry:5px;
    classDef interface fill:#fff,stroke:#388e3c,stroke-width:2px,color:#000;

    C_Pagamento["«Componente»<br>Pagamento"]:::componente
    I_Pagamento(("IPagamento<br>Service")):::interface

    I_Locacao(("ILocacao<br>Service")):::interface

    C_Pagamento --- I_Pagamento
    C_Pagamento -. "requer" .-> I_Locacao
```

---

## 4.4. Diagrama de Componentes Consolidado

O diagrama final ilustra a arquitetura completa do sistema **Locafácil**, consolidando todas as interfaces fornecidas (representadas pelas linhas contínuas e círculos) e as dependências estruturais (representadas pelas linhas tracejadas).

```mermaid
flowchart TD

%% Definição de estilos para os elementos
classDef componente fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000,rx:5px,ry:5px;
classDef interface fill:#fff,stroke:#388e3c,stroke-width:2px,color:#000;

%% Declaração dos Componentes
C_Produto["«Componente»<br>Produto"]:::componente
C_Locacao["«Componente»<br>Locação"]:::componente
C_Seguro["«Componente»<br>Seguro"]:::componente
C_Pagamento["«Componente»<br>Pagamento"]:::componente

%% Declaração das Interfaces Fornecidas (Representando o "Lollipop")
I_Produto(("IProduto<br>Service")):::interface
I_Locacao(("ILocacao<br>Service")):::interface
I_Seguro(("ISeguro<br>Service")):::interface
I_Pagamento(("IPagamento<br>Service")):::interface

%% Conexão Realização: Componentes fornecendo suas interfaces (linha contínua)
C_Produto --- I_Produto
C_Locacao --- I_Locacao
C_Seguro --- I_Seguro
C_Pagamento --- I_Pagamento

%% Conexão Dependência: Componentes requerendo as interfaces (linha tracejada)
C_Locacao -. "requer" .-> I_Produto
C_Locacao -. "requer" .-> I_Seguro
C_Pagamento -. "requer" .-> I_Locacao
```
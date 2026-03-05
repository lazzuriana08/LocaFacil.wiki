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
* **visualizarProdutos():** Retorna a lista de produtos disponíveis no sistema.
* **obterDetalhesProduto(idProduto):** Exibe informações técnicas e descritivas de um item.
* **verificarDisponibilidade(idProduto, prazo):** Valida se o item está livre para as datas solicitadas.

### `<<interface>> LocacaoService`
Gerencia o ciclo de vida do contrato de locação e o histórico do cliente.
* **iniciarLocacao(idUsuario, idProduto, prazo):** Inicia o processo de reserva de um item (automóvel/eletrônico).
* **registrarLocacao(dadosLocacao):** Finaliza o registro com o status "aguardando pagamento".
* **consultarHistorico(idUsuario):** Recupera a lista de locações realizadas por um usuário.

### `<<interface>> SeguroService`
Interface especializada para a categoria de automóveis.
* **listarOpcoesSeguro():** Apresenta os tipos de seguros disponíveis para o item selecionado.
* **vincularSeguro(idLocacao, idSeguro):** Associa a modalidade de seguro escolhida a uma locação específica.

### `<<interface>> PagamentoService`
Interface de integração para o processamento financeiro e comunicação com o gateway.
* **processarPagamento(idLocacao, dadosPagamento):** Envia os dados para a operadora financeira.
* **confirmarPagamento(idTransacao):** Recebe a confirmação de sucesso e atualiza o status da locação no sistema.

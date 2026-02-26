# Diagramas de caso de uso - Locafácil

```mermaid
flowchart LR
    %% Atores
    Usuario[Usuário]
    Gateway[Gateway de Pagamento]

    %% Fronteira do Sistema
    subgraph LocaFacil["Sistema LocaFácil"]
        CU1((Consultar Produtos))
        CU2((Selecionar Produto))
        CU3((Realizar Locação))
        CU4((Selecionar Seguro))
        CU5((Efetuar Pagamento))
        CU6((Consultar Locações))
    end

    %% Relacionamentos Ator → Casos de Uso
    Usuario --> CU1
    Usuario --> CU2
    Usuario --> CU3
    Usuario --> CU5
    Usuario --> CU6

    %% Relacionamentos entre Casos de Uso
    CU3 -. "<<include>>" .-> CU4
    CU5 --> Gateway
```
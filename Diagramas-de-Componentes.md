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

---

## 1) Interfaces com o usuário (Pessoa física / Empresa)

As interfaces abaixo representam as funcionalidades acessadas pelo ator **Usuário** (normalmente por telas no Frontend React e por endpoints equivalentes na API):

1. **Interface de Cadastro de Usuário**
   - **Finalidade:** permitir que o usuário informe dados e crie conta.
   - **Entradas:** dados do usuário.
   - **Saídas:** confirmação de cadastro (“cadastro realizado”) ou mensagens de validação.

2. **Interface de Consulta de Produtos** *(Caso de uso: “Consultar Produtos”)*
   - **Finalidade:** listar e/ou buscar itens disponíveis para locação.
   - **Entradas:** filtros (categoria automóveis/eletrônicos, prazo, etc. — implícitos).
   - **Saídas:** lista de produtos e seus detalhes.

3. **Interface de Seleção de Produto** *(Caso de uso: “Selecionar Produto”)*
   - **Finalidade:** escolher um item específico para iniciar a locação.
   - **Entradas:** produto selecionado (ex.: identificador) e parâmetros de locação (ex.: prazo).
   - **Saídas:** produto selecionado e pronto para compor uma locação (resumo/confirmação).

4. **Interface de Realização de Locação** *(Caso de uso: “Realizar Locação” / Processo “Locação”)*
   - **Finalidade:** efetivar a locação do produto escolhido.
   - **Entradas:** seleção do produto, prazo de locação e (para automóveis) opção de seguro.
   - **Saídas:** **Identificador da locação (ID)** e status/confirmação.

5. **Interface de Seleção de Seguro (somente automóveis)** *(Caso de uso: “Selecionar Seguro”, incluído em “Realizar Locação”)*
   - **Finalidade:** permitir ao usuário contratar ou não seguro e escolher a opção.
   - **Entradas:** opções de seguro e dados do automóvel/locação.
   - **Saídas:** seguro selecionado vinculado à locação.

6. **Interface de Pagamento** *(Caso de uso: “Efetuar Pagamento” / Processo “Pagamento”)*
   - **Finalidade:** escolher método e submeter dados para pagamento.
   - **Entradas:** método de pagamento e dados de pagamento.
   - **Saídas:** status do pagamento (aprovado/recusado). Se aprovado, habilita a emissão de NF-e.

7. **Interface de Consulta de Locações** *(Caso de uso: “Consultar Locações”)*
   - **Finalidade:** visualizar histórico e status das locações do usuário.
   - **Entradas:** usuário autenticado e filtros (período/status — implícitos).
   - **Saídas:** lista/detalhes das locações.

---

## 2) Interfaces com sistemas externos (integrações)

As interfaces abaixo representam as interações entre o LocaFácil e serviços fora do sistema:

1. **Interface com o Gateway de Pagamento** *(Ator externo: “Gateway de Pagamento”)*
   - **Finalidade:** processar o pagamento da locação.
   - **Natureza:** integração via API (backend ↔ gateway).
   - **Entradas:** solicitação de cobrança/pagamento (valor, referência da locação etc.).
   - **Saídas:** retorno de aprovação/negação (e possivelmente eventos/webhooks).

2. **Interface de Emissão/Entrega de NF-e**
   - **Observação:** na wiki, a etapa final do pagamento aprovado é “Emitir NF-e da locação”.
   - **Finalidade:** gerar e disponibilizar a nota fiscal eletrônica vinculada à locação.
   - **Entradas:** dados da locação e confirmação de pagamento aprovado.
   - **Saídas:** NF-e emitida (documento e/ou identificador).

---

## 3) Interfaces internas (entre camadas)

Considerando a arquitetura descrita (Frontend em **React** e API **Node.js** serverless na **Vercel**, com **PostgreSQL** na **Neon**), existe uma interface técnica central:

- **Interface Frontend ↔ Backend (API HTTP/REST)**
  - **Finalidade:** permitir que o frontend consuma os serviços do backend.
  - **Escopo funcional típico (mapeando os casos de uso):**
    - cadastro de usuários;
    - consulta e seleção de produtos;
    - criação/registro de locações;
    - seleção de seguro (quando aplicável);
    - pagamento e confirmação;
    - consulta de locações.
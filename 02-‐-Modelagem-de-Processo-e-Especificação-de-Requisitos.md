# Modelagem de Processo e Especificação de Requisitos — Caso de Uso: Realizar Locação (LocaFácil)

---

## 1) Processo de negócio selecionado

### Processo escolhido
**Realizar Locação**

### Justificativa da escolha
O processo de locação foi selecionado por:
- possuir várias etapas;
- envolver decisões (disponibilidade e necessidade de seguro);
- manipular dados de negócio (produto, prazo, locação e seguro);
- conter regras de negócio claras;
- ser base para integração com etapas posteriores (ex.: pagamento).


---

## 2) Diagrama BPMN do processo TO-BE (apenas Realizar Locação)

![diagrama TO-Be](https://github.com/lazzuriana08/LocaFacil/blob/main/BPMN_.drawio.png)

---

## 3) Descrição das tarefas do processo

| Código | Tarefa | Descrição |
|---|---|---|
| T01 | Seleção produto | O usuário acessa a interface e seleciona qual o produto que ele quer realizar a locação. |
| T02 | Informar prazo de locação | O usuário define o período desejado para locação do produto previamente selecionado. |
| T03 | Verificar disponibilidade do produto | O sistema valida se o produto está disponível para o prazo informado. |
| T04 | Iniciar locação | Com disponibilidade confirmada, o sistema inicia a locação para o usuário autenticado. |
| T05 | Verificar tipo do produto | O sistema identifica se o item é automóvel ou eletrônico. |
| T06 | Solicitar seleção de seguro | Quando o produto é automóvel, o sistema solicita ao usuário a escolha do seguro. |
| T07 | Associar seguro à locação | O sistema vincula o seguro escolhido ao registro da locação (quando aplicável). |
| T08 | Registrar locação | O sistema registra a locação com status **“aguardando pagamento”**. |
| T09 | Informar indisponibilidade | Se não houver disponibilidade, o sistema informa o usuário e encerra o processo de locação. |

---

## 4) Regras de Negócio (RN)

- **RN01**: A locação só pode ser iniciada se o produto estiver disponível no prazo informado.
- **RN02**: O usuário deve estar autenticado para realizar a locação.
- **RN03**: O produto deve ter sido previamente selecionado no sistema.
- **RN04**: Para produtos da categoria **automóvel**, a etapa de seleção de seguro deve ser executada.
- **RN05**: Para produtos que não sejam automóveis, a locação segue sem seleção de seguro.
- **RN06**: Ao final do fluxo principal, a locação deve ser registrada com status **“aguardando pagamento”**.
- **RN07**: Em caso de indisponibilidade do produto, o processo de locação deve ser encerrado sem registro da locação.

---

## 5) Diagrama de Casos de Uso (UML) — somente o caso escolhido

```mermaid
flowchart LR
  %% Atores
  A[Usuário]
  B[Componente de Seguro]

  %% Fronteira do sistema
  subgraph SYS["Sistema LocaFácil"]
    direction TB
    UC2([UC-02<br/>Realizar Locação])
    UC3([UC-03<br/>Selecionar Seguro])
  end

  %% Associações
  A --- UC2
  B --- UC3

  %% Relacionamento entre casos de uso
  UC2 -. "<<include>>" .-> UC3
```

---

## 6) Requisitos Não Funcionais (RNF)

- **RNF01 — Desempenho:** a verificação de disponibilidade do produto deve ser concluída em até **2 segundos** em 95% das requisições.
- **RNF02 — Confiabilidade:** o registro da locação deve garantir persistência do status **“aguardando pagamento”** sem perda de dados.
- **RNF03 — Auditabilidade:** o sistema deve registrar logs das etapas críticas (início, validação de disponibilidade, seleção de seguro e registro da locação).
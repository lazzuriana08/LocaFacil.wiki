# Modelagem de Processo TO-BE — Caso de Uso: Realizar Locação (LocaFácil)

## Objetivo

Modelar o processo de negócio **TO-BE** do sistema **LocaFácil** utilizando **BPMN**, com nível de detalhe suficiente para permitir posteriormente a identificação de operações e serviços.  
Especificar os requisitos do sistema consistentes com o processo de negócio modelado.

---

## 1) Processo de negócio selecionado

### Processo escolhido
**Realizar Locação**

### Contexto do domínio
O sistema LocaFácil atua na **locação de automóveis e eletrônicos**, para pessoas físicas e empresas.

### Justificativa da escolha
O processo de locação foi selecionado por:
- possuir várias etapas;
- envolver decisões (disponibilidade e necessidade de seguro);
- manipular dados de negócio (produto, prazo, locação e seguro);
- conter regras de negócio claras;
- ser base para integração com etapas posteriores (ex.: pagamento).

---

## 2) Diagrama BPMN do processo TO-BE (apenas Realizar Locação)

> **Observação:** Diagrama restrito ao caso de uso escolhido (**Realizar Locação**), sem incluir o processo de pagamento.

```mermaid
flowchart LR
  subgraph U["Usuário"]
    U0((Início))
    U1[Informar prazo de locação]
    U2((Fim - locação solicitada))
    U3((Fim - processo encerrado))
  end

  subgraph S["Sistema LocaFácil"]
    S1[Verificar disponibilidade do produto]
    G1{Produto disponível?}
    S2[Iniciar locação]
    G2{Produto é automóvel?}
    S3[Solicitar seleção de seguro]
    S4[Associar seguro à locação]
    S5[Registrar locação com status aguardando pagamento]
    S6[Informar produto indisponível]
  end

  %% Fluxo principal
  U0 --> U1 --> S1 --> G1
  G1 -- Sim --> S2 --> G2

  %% Fluxo com seguro (automóvel)
  G2 -- Sim --> S3 --> S4 --> S5 --> U2

  %% Fluxo sem seguro (eletrônico)
  G2 -- Não --> S5 --> U2

  %% Fluxo alternativo
  G1 -- Não --> S6 --> U3
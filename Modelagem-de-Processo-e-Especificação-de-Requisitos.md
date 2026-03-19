```mermaid
flowchart LR
  %% Lanes
  subgraph U["Usuário"]
    U0((Início))
    U1[Consultar e selecionar produto]
    U2[Informar prazo de locação]
    U3{Produto é automóvel?}
    U4[Selecionar seguro]
    U5[Escolher método de pagamento]
    U6[Informar dados de pagamento]
    U7((Fim))
  end

  subgraph S["Sistema LocaFácil"]
    S1[Verificar disponibilidade do produto]
    G1{Produto disponível?}
    S2[Iniciar locação]
    S3[Registrar locação - status aguardando pagamento]
    S4[Gerar identificador da locação]
    S5[Enviar dados ao gateway]
    G2{Pagamento aprovado?}
    S6[Atualizar locação para status paga]
    S7[Emitir NFe da locação]
    S8[Informar indisponibilidade do produto]
    S9[Solicitar novo método de pagamento]
  end

  subgraph P["Gateway de Pagamento"]
    P1[Processar pagamento]
  end

  %% Fluxo principal
  U0 --> U1 --> U2 --> S1 --> G1
  G1 -- Não --> S8 --> U7
  G1 -- Sim --> S2 --> U3

  %% Decisão seguro
  U3 -- Sim --> U4 --> S3
  U3 -- Não --> S3

  %% Continuação
  S3 --> S4 --> U5 --> U6 --> S5 --> P1 --> G2
  G2 -- Não --> S9 --> U5
  G2 -- Sim --> S6 --> S7 --> U7
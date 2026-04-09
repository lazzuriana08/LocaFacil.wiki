# Análise de Serviços — LocaFácil (Processo TO-BE: “Realizar Locação”)

## 1. Introdução

Este documento apresenta a análise de serviços baseada no processo **TO-BE** do sistema **LocaFácil**, com foco no processo de negócio **“Realizar Locação”**. O objetivo é **identificar operações candidatas (operações que o sistema deve executar)** a partir das tarefas e decisões do processo, **agrupá-las por entidade do domínio ou contexto lógico**, e **definir serviços** (classificados como **serviço de entidade**, **serviço de tarefa** e **serviço utilitário**) com base em boas práticas de coesão, baixo acoplamento e nomenclatura consistente.


---

## 2. Operações Candidatas Identificadas

Com base no diagrama BPMN do processo TO-BE (“Realizar Locação”), foram identificadas as seguintes operações que o sistema deverá executar:

| ID | TO - BE | Operação (Sistema) | Descrição |
|---|---|---|---|
| OP-01 | |consultarProduto() | Sistema consulta e retorna os dados do produto escolhido |
| OP-02 | |validarPrazoLocacao() | Sistema valida regras do prazo solicitado para locação |
| OP-03 | |verificarDisponibilidadeProduto() | Sistema valida se o produto está disponível no período informado |
| OP-04 | |iniciarLocacao() | Sistema inicia uma locação (rascunho) com dados mínimos e regras aplicadas |
| OP-05 | |obterTipoProduto() | Sistema identifica o tipo/categoria do produto (ex.: Automóvel, Eletrônico) |
| OP-06 | |listarSegurosDisponiveis() | Sistema lista opções de seguro aplicáveis ao tipo de produto |
| OP-07 | |calcularSeguroLocacao() | Sistema calcula prêmio total do seguro para o prazo da locação |
| OP-08 | |vincularSeguroNaLocacao() | Sistema associa seguro selecionado à locação |
| OP-09 | |registrarLocacao() | Sistema persiste a locação com status inicial apropriado (ex.: “aguardando pagamento”) |
| OP-10 | |notificarIndisponibilidade() | Sistema notifica o usuário sobre indisponibilidade e orienta próximos passos |


---

## 3. Agrupamento de Operações por Entidade/Contexto

As operações foram agrupadas conforme entidades do domínio e contextos lógicos, buscando **alta coesão** (responsabilidades relacionadas juntas) e **baixo acoplamento** (dependências mínimas entre serviços).

### 3.1 Contexto: PRODUTO
- OP-01: consultarProduto
- OP-03: verificarDisponibilidadeProduto
- OP-05: obterTipoProduto

### 3.2 Contexto: LOCAÇÃO (Processo/Orquestração)
- OP-02: validarPrazoLocacao
- OP-04: iniciarLocacao
- OP-09: registrarLocacao


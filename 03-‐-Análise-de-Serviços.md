<html><head></head><body><h1>Análise de Serviços - LocaFácil</h1>
<h2>1. Objetivo do Documento</h2>
<p>Este documento apresenta a <strong>análise de serviços</strong> baseada no processo <strong>TO-BE</strong> do sistema <strong>LocaFácil</strong>, com foco no processo de negócio <strong>"Realizar Locação"</strong>. O objetivo é <strong>identificar operações candidatas</strong>, <strong>agrupá-las por entidade do domínio</strong>, definir serviços e classificá-los como <strong>serviço de entidade</strong>, <strong>serviço de tarefa</strong> ou <strong>serviço utilitário</strong>, seguindo as boas práticas de <strong>Engenharia de Software Baseada em Componentes (ESBC)</strong>.</p>
<hr>
<h2>2. Identificação de Operações Candidatas</h2>
<p>Com base no diagrama BPMN do processo TO-BE ("Realizar Locação"), foram identificadas as seguintes operações que o sistema deverá executar:</p>

ID | Tarefa do Processo (TO-BE) | Operação (Sistema) | Descrição
-- | -- | -- | --
OP-01 | Usuário seleciona o produto para locação | consultarProduto() | Sistema consulta e retorna os dados do produto escolhido
OP-02 | Usuário informa o prazo/período da locação | validarPrazoLocacao() | Sistema valida regras do prazo solicitado para locação
OP-03 | Sistema verifica disponibilidade do produto no período | verificarDisponibilidadeProduto() | Sistema valida se o produto está disponível no período informado
OP-04 | Sistema inicia/solicita abertura da locação | iniciarLocacao() | Sistema inicia uma locação (rascunho) com dados mínimos e regras aplicadas
OP-05 | Sistema identifica o tipo/categoria do produto | obterTipoProduto() | Sistema identifica o tipo/categoria do produto (ex.: Automóvel, Eletrônico)
OP-06 | Sistema apresenta opções de seguro (quando aplicável) | listarSegurosDisponiveis() | Sistema lista opções de seguro aplicáveis ao tipo de produto
OP-07 | Usuário seleciona seguro e o sistema associa à locação | vincularSeguroNaLocacao() | Sistema associa seguro selecionado à locação
OP-08 | Sistema calcula valor do seguro no período | calcularSeguroLocacao() | Sistema calcula prêmio total do seguro para o prazo da locação
OP-09 | Sistema registra/confirma solicitação de locação | registrarLocacao() | Sistema persiste a locação com status inicial apropriado (ex.: "aguardando pagamento")


<p><strong>Data:</strong> Abril de 2026<br>
<strong>Disciplina:</strong> Laboratório de Engenharia de Software<br>
<strong>Instituição:</strong> Centro Universitário FEI</p></body></html>
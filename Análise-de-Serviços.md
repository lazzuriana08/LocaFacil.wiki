[[[[## 2.3 Descrição de Serviços

Descreva cada serviço, indicando: objetivo, operações, para cada operação detalhe dados de entrada, dados de saída e o passo a passo do fluxo lógico.

---

### Serviço "ProdutoService"

**Objetivo:** Gerenciar operações relacionadas ao catálogo de produtos disponíveis para locação, incluindo consulta de dados, verificação de disponibilidade e identificação de tipo/categoria.

**Operação:** consultarProduto()

**Dados de entrada:**
- idProduto: String

**Dados de saída:**
- Produto { idProduto, nome, precoDiario, categoria, status }

**Descrição da lógica:**
1. Validar formato do idProduto
2. Consultar produto no repositório por ID
3. Se encontrado, retornar dados do produto
4. Se não encontrado, retornar erro "Produto inexistente"

---

**Operação:** verificarDisponibilidadeProduto()

**Dados de entrada:**
- idProduto: String
- dataInicio: Date
- dataFim: Date

**Dados de saída:**
- Disponibilidade { disponivel: Boolean, motivo: String }

**Descrição da lógica:**
1. Validar se dataInicio <= dataFim
2. Consultar locações ativas do produto no período solicitado
3. Verificar se há sobreposição de datas
4. Se sem conflito, retornar { disponivel: true }
5. Se houver conflito, retornar { disponivel: false, motivo: "Período indisponível" }

---

**Operação:** obterTipoProduto()

**Dados de entrada:**
- idProduto: String

**Dados de saída:**
- tipoProduto: String (ex: "Automóvel" ou "Eletrônico")

**Descrição da lógica:**
1. Recuperar produto por ID
2. Extrair campo categoria/tipo
3. Validar se tipo é reconhecido no sistema
4. Retornar tipo do produto

---

### Serviço "LocacaoService"

**Objetivo:** Orquestrar o processo de locação, coordenando validação de prazos, verificação de disponibilidade de produtos e registro da locação com status inicial apropriado.

**Operação:** validarPrazoLocacao()

**Dados de entrada:**
- dataInicio: Date
- dataFim: Date

**Dados de saída:**
- PrazoValidado { dataInicio, dataFim, diasLocacao }

**Descrição da lógica:**
1. Validar se dataInicio >= data atual
2. Validar se dataFim > dataInicio
3. Calcular quantidade de dias de locação
4. Retornar objeto com dados validados

---

**Operação:** iniciarLocacao()

**Dados de entrada:**
- idUsuario: String
- idProduto: String
- dataInicio: Date
- dataFim: Date

**Dados de saída:**
- LocacaoRascunho { idLocacao, idUsuario, idProduto, prazo, valorParcial, status }

**Descrição da lógica:**
1. Validar se usuário existe e está autenticado
2. Chamar validarPrazoLocacao(dataInicio, dataFim)
3. Chamar ProdutoService.consultarProduto(idProduto)
4. Chamar ProdutoService.verificarDisponibilidadeProduto(idProduto, dataInicio, dataFim)
5. Se indisponível, chamar NotificacaoService.notificarIndisponibilidade() e retornar erro
6. Calcular valorParcial = diasLocacao × precoDiario
7. Criar locação em estado "EM_PREENCHIMENTO"
8. Retornar LocacaoRascunho com idLocacao gerado

---

**Operação:** registrarLocacao()

**Dados de entrada:**
- idLocacao: String

**Dados de saída:**
- Locacao { idLocacao, usuario, produto, prazo, seguro, valorTotal, status, dataRegistro }

**Descrição da lógica:**
1. Recuperar locação rascunho por idLocacao
2. Validar se todos os dados obrigatórios estão preenchidos (produto, usuário, prazo)
3. Recomputar valorTotal (com seguro, se houver)
4. Definir status como "AGUARDANDO_PAGAMENTO"
5. Registrar data/hora de criação
6. Persistir locação no banco de dados
7. Retornar locação registrada

---

### Serviço "SeguroService"

**Objetivo:** Gerenciar modalidades de seguro para produtos de locação e sua associação com locações, mantendo cálculos de prêmios e cobertura.

**Operação:** listarSegurosDisponiveis()

**Dados de entrada:**
- tipoProduto: String

**Dados de saída:**
- Array<Seguro> { idSeguro, nome, cobertura, premioDiario, descricao, tipoProduto }

**Descrição da lógica:**
1. Validar se tipoProduto é reconhecido
2. Consultar base de seguros
3. Filtrar seguros ativos e compatíveis com tipoProduto
4. Retornar lista com detalhes de cada opção

---

**Operação:** calcularSeguroLocacao()

**Dados de entrada:**
- idSeguro: String
- diasLocacao: Number

**Dados de saída:**
- CalculoSeguro { idSeguro, premioTotal, premioDiario }

**Descrição da lógica:**
1. Validar se diasLocacao > 0
2. Recuperar dados do seguro por ID
3. Calcular premioTotal = diasLocacao × premioDiario
4. Retornar cálculo do seguro

---

**Operação:** vincularSeguroNaLocacao()

**Dados de entrada:**
- idLocacao: String
- idSeguro: String

**Dados de saída:**
- LocacaoAtualizada { idLocacao, idSeguro, premioTotal, valorTotal }

**Descrição da lógica:**
1. Validar se locação existe e está em status "EM_PREENCHIMENTO"
2. Validar compatibilidade entre seguro e tipo de produto da locação
3. Chamar calcularSeguroLocacao() para obter prêmio
4. Associar seguro à locação
5. Atualizar valorTotal = valorParcial + premioTotal
6. Persistir alteração na locação
7. Retornar locação atualizada

---

### Serviço "NotificacaoService"

**Objetivo:** Fornecer mecanismos transversais de comunicação e notificação utilizáveis por diferentes serviços, padronizando mensagens e registros de auditoria.

**Operação:** notificarIndisponibilidade()

**Dados de entrada:**
- idProduto: String
- dataInicio: Date
- dataFim: Date

**Dados de saída:**
- Notificacao { mensagem: String, codigo: String, nivel: String, dataHora: Date }

**Descrição da lógica:**
1. Formatar mensagem com dados do produto e período solicitado
2. Gerar código de notificação (ex: "PRODUTO_INDISPONIVEL")
3. Definir nível de severidade (ex: "INFO")
4. Registrar evento em log/auditoria
5. Retornar notificação estruturada

---](https://github.com/copilot/c/a176c74e-c7c0-4f38-9879-464734fe30a3)](https://github.com/copilot/c/a176c74e-c7c0-4f38-9879-464734fe30a3)https://github.com/copilot/c/a176c74e-c7c0-4f38-9879-464734fe30a3https://github.com/copilot/c/a176c74e-c7c0-4f38-9879-464734fe30a3https://github.com/copilot/c/a176c74e-c7c0-4f38-9879-464734fe30a3https://github.com/copilot/c/a176c74e-c7c0-4f38-9879-464734fe30a3](https://github.com/copilot/c/a176c74e-c7c0-4f38-9879-464734fe30a3)](https://github.com/copilot/share/424f1398-0220-80e5-b153-ba0e80da2164)


https://github.com/copilot/share/424f1398-0220-80e5-b153-ba0e80da2164
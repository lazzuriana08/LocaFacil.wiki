<html><body>
<!--StartFragment--><h3>1. <strong>Estilo de Coordenação Adotado: ORQUESTRAÇÃO</strong></h3>
<h4><strong>Definição</strong></h4>
<p>A arquitetura da LocaFácil adota o padrão de <strong>Orquestração</strong>, onde um componente central coordena e controla o fluxo de execução entre os demais serviços.</p>
<h4><strong>Justificativa da Escolha</strong></h4>

Aspecto | Justificativa
-- | --
Componente Orquestrador Principal | LocacaoComponent funciona como orquestrador, coordenando as ações de ProdutoService e SeguroService
Controle Centralizado do Fluxo | A lógica de negócio central reside em LocacaoComponent.iniciarLocacao(), que decide quando e como chamar outros serviços
Decisões Condicionais Centralizadas | LocacaoComponent verifica disponibilidade, calcula preços e determina o próximo passo
Ausência de Comunicação Direta Entre Serviços | ProdutoComponent não conhece SeguroComponent; toda comunicação é mediada por LocacaoComponent
Fluxo Sequencial Controlado | A ordem de execução é explícita: 1) Verificar disponibilidade 2) Obter detalhes 3) Calcular 4) Registrar
Facilitação de Testes | Componentes podem ser facilmente mockados, pois o orquestrador conhece todas as dependências

<!--EndFragment-->
</body>
</html>

<html><body>
<!--StartFragment--><h3>2. <strong>Diagrama de Interação Entre Serviços</strong></h3>
<h4><strong>2.1 Diagrama da Arquitetura de Componentes</strong></h4>
<figure class="CodeBlock-module__container___ry3V CodeBlock-module__immersive__Gmg6o" aria-labelledby="_r_i9_"><div class="CodeBlock-module__header__tJzrz"><span class="LanguageDot-module__languageDot__WZEoH"></span><span id="_r_i9_" class="CodeBlock-module__languageName__iQIeg">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy"><div class="CodeBlock-module__copyContent__qV51h"></div></div><div class="CodeBlock-module__codeContainer___2Otq"><pre class="CodeBlock-module__code__N23o9" tabindex="0"><code class="">┌──────────────────────────────────────────────────────────────────────┐
│                         CAMADA DE ROTAS (Express)                    │
│  GET /api/rentals  │  POST /api/rentals  │  POST /api/rentals/:id/payment
└──────────────────────┬───────────────────────┬─────────────────────────┘
                       │                       │
                       ▼                       ▼
        ┌──────────────────────┐  ┌──────────────────────┐
        │   LocacaoComponent   │  │  PagamentoComponent  │
        │  (ORQUESTRADOR)      │  │                      │
        └────────┬─────────────┘  └──────┬───────────────┘
                 │                        │
        ┌────────┴────────┐               │
        │                 │               │
        ▼                 ▼               ▼
   ┌─────────────┐  ┌──────────────┐  ┌──────────────┐
   │  ProdutoSvc │  │ SeguroService│  │ LocacaoService
   │             │  │              │  │ (requisitado)
   └─────────────┘  └──────────────┘  └──────────────┘
</code></pre></div></figure>
<hr>
<h4><strong>2.2 Fluxo de Coordenação - Iniciar uma Locação</strong></h4>
<figure class="CodeBlock-module__container___ry3V CodeBlock-module__immersive__Gmg6o" aria-labelledby="_r_if_"><div class="CodeBlock-module__header__tJzrz"><span class="LanguageDot-module__languageDot__WZEoH"></span><span id="_r_if_" class="CodeBlock-module__languageName__iQIeg">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy"><div class="CodeBlock-module__copyContent__qV51h"></div></div><div class="CodeBlock-module__codeContainer___2Otq"><pre class="CodeBlock-module__code__N23o9" tabindex="0"><code class="">                    Cliente HTTP
                         │
                         │ POST /api/rentals
                         │ { vehicle_id, dates, insurance }
                         ▼
                    ┌──────────────┐
                    │  rentals.js  │ (Rota)
                    │  (Route)     │
                    └──────┬───────┘
                           │
                           │ req.user.id, idProduto, prazo
                           ▼
        ┌──────────────────────────────────────────┐
        │   LocacaoComponent.iniciarLocacao()      │ ◄─ ORQUESTRADOR
        │   (Controlador Central do Fluxo)         │
        └────┬──────────────────────────────────────┘
             │
             │ [PASSO 1] Verificar Disponibilidade
             ▼
        ┌─────────────────────────────────┐
        │ ProdutoComponent                │
        │ .verificarDisponibilidade(      │
        │   idProduto, tipo)              │
        └────────┬────────────────────────┘
                 │ → acessa Vehicle/Electronic Model
                 │
        ◄────────┘ retorna: true/false
        │
        │ [PASSO 2] SE disponível: Obter Detalhes
        ▼
        ┌─────────────────────────────────┐
        │ ProdutoComponent                │
        │ .obterDetalhesProduto(          │
        │   idProduto, tipo)              │
        └────────┬────────────────────────┘
                 │ → acessa VehicleModel.findById()
                 │ → retorna { daily_price, ... }
                 │
        ◄────────┘
        │
        │ [PASSO 3] Calcular Preço Final
        ▼
        ┌─────────────────────────────────┐
        │ LocacaoComponent (continua)     │
        │ • total_days = (end - start)    │
        │ • total_price = daily_rate × days
        │ • insurance_price (se selecionado)
        │ • final_total = total_price +   │
        │              (insurance × days) │
        └────────┬────────────────────────┘
                 │
        ◄────────┘
        │
        │ [PASSO 4] Registrar Locação
        ▼
        ┌──────────────────────────────────┐
        │ LocacaoComponent                 │
        │ .registrarLocacao(dadosLocacao)  │
        └────────┬─────────────────────────┘
                 │ → RentalModel.create()
                 │ → INSERT INTO rentals
                 │ → retorna { id, status, ... }
                 │
        ◄────────┘
        │
        └─► Resposta ao Cliente
            { message: 'Locação criada', rental }
</code></pre></div></figure>
<hr>
<h4><strong>2.3 Fluxo de Coordenação - Processar Pagamento</strong></h4>
<figure class="CodeBlock-module__container___ry3V CodeBlock-module__immersive__Gmg6o" aria-labelledby="_r_il_"><div class="CodeBlock-module__header__tJzrz"><span class="LanguageDot-module__languageDot__WZEoH"></span><span id="_r_il_" class="CodeBlock-module__languageName__iQIeg">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy"><div class="CodeBlock-module__copyContent__qV51h"></div></div><div class="CodeBlock-module__codeContainer___2Otq"><pre class="CodeBlock-module__code__N23o9" tabindex="0"><code class="">                    Cliente HTTP
                         │
                         │ POST /api/rentals/:id/payment
                         ▼
                    ┌──────────────┐
                    │  rentals.js  │ (Rota)
                    └──────┬───────┘
                           │
                           │ idLocacao, dadosPagamento
                           ▼
        ┌────────────────────────────────────────┐
        │   PagamentoComponent                   │ ◄─ ORQUESTRADOR
        │   .processarPagamento(idLocacao, dados)│
        └────┬───────────────────────────────────┘
             │
             │ [PASSO 1] Validar Locação
             ▼
        ┌──────────────────────────────────┐
        │ LocacaoService (requerida)       │
        │ .buscarLocacao(idLocacao)        │
        └────────┬─────────────────────────┘
                 │ → RentalModel.findById()
                 │ → retorna locação ou null
                 │
        ◄────────┘
        │
        │ [PASSO 2] Verificações
        │ • locação existe?
        │ • status !== 'cancelled'?
        │ • payment_status !== 'confirmed'?
        ▼
        ┌──────────────────────────────────┐
        │ PagamentoComponent (valida)      │
        │ throw Error se falhar            │
        └────────┬─────────────────────────┘
                 │
        ◄────────┘
        │
        │ [PASSO 3] Simular Gateway de Pagamento
        │ (sem integração real neste momento)
        ▼
        ┌──────────────────────────────────┐
        │ PagamentoComponent               │
        │ .confirmarPagamento(idTransacao) │
        └────────┬─────────────────────────┘
                 │
                 │ [PASSO 4] Atualizar Status
                 ▼
        ┌──────────────────────────────────┐
        │ LocacaoService                   │
        │ .atualizarPagamento(             │
        │   idTransacao, 'confirmed')      │
        └────────┬─────────────────────────┘
                 │ → RentalModel.updatePaymentStatus()
                 │ → UPDATE rentals payment_status
                 │
        ◄────────┘
        │
        └─► Resposta ao Cliente
            { message: 'Pagamento ok', rental }
</code></pre></div></figure>
<hr>
<h4><strong>2.4 Matriz de Dependências e Comunicação</strong></h4>
<figure class="CodeBlock-module__container___ry3V CodeBlock-module__immersive__Gmg6o" aria-labelledby="_r_ir_"><div class="CodeBlock-module__header__tJzrz"><span class="LanguageDot-module__languageDot__WZEoH"></span><span id="_r_ir_" class="CodeBlock-module__languageName__iQIeg">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy"><div class="CodeBlock-module__copyContent__qV51h"></div></div><div class="CodeBlock-module__codeContainer___2Otq"><pre class="CodeBlock-module__code__N23o9" tabindex="0"><code class="">┌────────────────────┬──────────────────────────────────────────┐
│   COMPONENTE       │  REQUER / COMUNICA COM                  │
├────────────────────┼──────────────────────────────────────────┤
│ ProdutoComponent   │ • Nenhuma dependência                    │
│                    │ • Acessa: VehicleModel, ElectronicModel  │
├────────────────────┼──────────────────────────────────────────┤
│ SeguroComponent    │ • Nenhuma dependência                    │
│                    │ • Acessa: InsuranceModel                 │
├────────────────────┼──────────────────────────────────────────┤
│ LocacaoComponent   │ • REQUER: ProdutoService ◄─ Injeção      │
│ (ORQUESTRADOR)     │ • REQUER: SeguroService  ◄─ Injeção      │
│                    │ • Acessa: RentalModel                    │
│                    │ • FORNECE: LocacaoService                │
├────────────────────┼──────────────────────────────────────────┤
│ PagamentoComponent │ • REQUER: LocacaoService ◄─ Injeção      │
│                    │ • FORNECE: PagamentoService              │
└────────────────────┴──────────────────────────────────────────┘
</code></pre></div></figure>
<hr>
<h3>3. <strong>Sequência de Execução Completa do Caso de Uso Principal</strong></h3>
<figure class="CodeBlock-module__container___ry3V CodeBlock-module__immersive__Gmg6o" aria-labelledby="_r_j1_"><div class="CodeBlock-module__header__tJzrz"><span class="LanguageDot-module__languageDot__WZEoH"></span><span id="_r_j1_" class="CodeBlock-module__languageName__iQIeg">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy"><div class="CodeBlock-module__copyContent__qV51h"></div></div><div class="CodeBlock-module__codeContainer___2Otq"><pre class="CodeBlock-module__code__N23o9" tabindex="0"><code class="">┌─────────────────────────────────────────────────────────────────────────┐
│  CASO DE USO: Usuário cria uma locação e processa o pagamento          │
└─────────────────────────────────────────────────────────────────────────┘

TEMPO │ ATOR                    │ AÇÃO / MENSAGEM
─────┼────────────────────────┼──────────────────────────────────────
  1  │ Cliente (Frontend)      │ POST /api/rentals
     │                        │ { vehicle_id: 1, dates, insurance }
     │
  2  │ Express Route           │ rentals.js valida dados de entrada
     │ (rentals.js)           │ • Datas obrigatórias?
     │                        │ • Duração &gt; 0?
     │
  3  │ LocacaoComponent        │ iniciarLocacao(userId, idProduto, prazo)
     │ (ORQUESTRADOR)         │ ─ Controlador central do fluxo
     │
  4  │ LocacaoComponent →      │ produtoService.verificarDisponibilidade()
     │ ProdutoComponent        │ ─ Pergunta: "Produto está disponível?"
     │
  5  │ ProdutoComponent        │ acessa Vehicle.findById(1)
     │ (consultando BD)        │ → status === 'available'?
     │
  6  │ ProdutoComponent →      │ retorna: true / false
     │ LocacaoComponent        │
     │
  7  │ LocacaoComponent        │ SE não disponível:
     │ (DECISÃO)              │   throw Error('Produto indisponível')
     │
  8  │ LocacaoComponent →      │ SE disponível:
     │ ProdutoComponent        │ produtoService.obterDetalhesProduto()
     │
  9  │ ProdutoComponent        │ acessa Vehicle.findById(1)
     │ (consultando BD)        │ retorna { id, name, daily_price, ... }
     │
 10  │ ProdutoComponent →      │ retorna: { daily_price: 100 }
     │ LocacaoComponent        │
     │
 11  │ LocacaoComponent        │ Calcula:
     │ (PROCESSAMENTO LÓGICO)  │ • totalDays = 3
     │                        │ • totalPrice = 100 × 3 = 300
     │                        │ • insurancePrice = 25 × 3 = 75
     │                        │ • finalTotal = 300 + 75 = 375
     │
 12  │ LocacaoComponent        │ registrarLocacao({
     │                        │   user_id, vehicle_id, rental_type,
     │                        │   start_date, end_date, total_days,
     │                        │   daily_rate, total_price,
     │                        │   insurance_selected, insurance_price,
     │                        │   final_total
     │                        │ })
     │
 13  │ LocacaoComponent →      │ RentalModel.create()
     │ RentalModel             │
     │ (BD: PostgreSQL)        │ INSERT INTO rentals VALUES (...)
     │
 14  │ RentalModel →           │ retorna: { id: 42, status: 'pending', ... }
     │ LocacaoComponent        │
     │
 15  │ LocacaoComponent →      │ HTTP 201 Created
     │ Express Route           │ { message: 'Locação criada', rental: {...} }
     │
 16  │ Express Route →         │ Resposta ao Cliente
     │ Cliente (Frontend)      │
     │
─────┼────────────────────────┼──────────────────────────────────────
 17  │ Cliente (Frontend)      │ POST /api/rentals/42/payment
     │                        │ { cardToken, amount }
     │
 18  │ Express Route           │ Valida autenticação (authMiddleware)
     │ (rentals.js)           │
     │
 19  │ PagamentoComponent      │ processarPagamento(idLocacao=42, dados)
     │ (ORQUESTRADOR)         │ ─ Controlador central
     │
 20  │ PagamentoComponent →    │ locacaoService.buscarLocacao(42)
     │ LocacaoComponent        │
     │
 21  │ LocacaoComponent →      │ RentalModel.findById(42)
     │ RentalModel             │
     │ (BD)                   │ SELECT * FROM rentals WHERE id=42
     │
 22  │ RentalModel →           │ retorna: { id: 42, status: 'pending',
     │ LocacaoComponent        │           payment_status: 'pending', ... }
     │
 23  │ LocacaoComponent →      │ retorna locação
     │ PagamentoComponent      │
     │
 24  │ PagamentoComponent      │ Validações:
     │ (VERIFICAÇÕES)         │ • locação existe? ✓
     │                        │ • status !== 'cancelled'? ✓
     │                        │ • payment_status !== 'confirmed'? ✓
     │
 25  │ PagamentoComponent      │ [Simulação de Gateway]
     │ (PROCESSAMENTO)        │ (sem integração real)
     │
 26  │ PagamentoComponent      │ confirmarPagamento(42)
     │                        │
 27  │ PagamentoComponent →    │ locacaoService.atualizarPagamento(
     │ LocacaoComponent        │   42, 'confirmed')
     │
 28  │ LocacaoComponent →      │ RentalModel.updatePaymentStatus(
     │ RentalModel             │   42, 'confirmed')
     │ (BD)                   │
     │                        │ UPDATE rentals
     │                        │ SET payment_status = 'confirmed'
     │                        │ WHERE id = 42
     │
 29  │ RentalModel →           │ retorna: { id: 42, ...,
     │ LocacaoComponent        │           payment_status: 'confirmed' }
     │
 30  │ LocacaoComponent →      │ retorna rental atualizado
     │ PagamentoComponent      │
     │
 31  │ PagamentoComponent →    │ HTTP 200 OK
     │ Express Route           │ { message: 'Pagamento ok', rental: {...} }
     │
 32  │ Express Route →         │ Resposta ao Cliente
     │ Cliente (Frontend)      │
     │
└─────────────────────────────────────────────────────────────────────────┘
</code></pre></div></figure>
<hr>
<h3>4. <strong>Mensagens Trocadas - Estrutura de Dados</strong></h3>
<h4><strong>4.1 Iniciar Locação</strong></h4>
<figure class="CodeBlock-module__container___ry3V CodeBlock-module__immersive__Gmg6o" aria-labelledby="_r_j7_"><div class="CodeBlock-module__header__tJzrz"><span style="background-color: rgb(241, 224, 90);" class="LanguageDot-module__languageDot__WZEoH"></span><span id="_r_j7_" class="CodeBlock-module__languageName__iQIeg">JavaScript</span></div><div class="CodeBlock-module__copyContainer__eNjNy"><div class="CodeBlock-module__copyContent__qV51h"></div></div><div class="CodeBlock-module__codeContainer___2Otq"><pre class="CodeBlock-module__code__N23o9" tabindex="0"><code class=""><span class="hljs-comment" node="[object Object]">// Mensagem de Entrada (Cliente → Route)</span>
{
  <span class="hljs-string" node="[object Object]">"vehicle_id"</span>: <span class="hljs-number" node="[object Object]">1</span>,              <span class="hljs-comment" node="[object Object]">// OU electronic_id</span>
  <span class="hljs-string" node="[object Object]">"start_date"</span>: <span class="hljs-string" node="[object Object]">"2026-03-20"</span>,
  <span class="hljs-string" node="[object Object]">"end_date"</span>: <span class="hljs-string" node="[object Object]">"2026-03-22"</span>,
  <span class="hljs-string" node="[object Object]">"insurance_selected"</span>: <span class="hljs-literal" node="[object Object]">true</span>,
  <span class="hljs-string" node="[object Object]">"insurance_price"</span>: <span class="hljs-number" node="[object Object]">25</span>
}

<span class="hljs-comment" node="[object Object]">// Mensagem Interna 1 (Route → LocacaoComponent)</span>
<span class="hljs-title function_" node="[object Object]">iniciarLocacao</span>(userId, idProduto=<span class="hljs-number" node="[object Object]">1</span>, {
  <span class="hljs-attr" node="[object Object]">tipo</span>: <span class="hljs-string" node="[object Object]">'vehicle'</span>,
  <span class="hljs-attr" node="[object Object]">start_date</span>: <span class="hljs-string" node="[object Object]">'2026-03-20'</span>,
  <span class="hljs-attr" node="[object Object]">end_date</span>: <span class="hljs-string" node="[object Object]">'2026-03-22'</span>,
  <span class="hljs-attr" node="[object Object]">insurance_selected</span>: <span class="hljs-literal" node="[object Object]">true</span>,
  <span class="hljs-attr" node="[object Object]">insurance_price</span>: <span class="hljs-number" node="[object Object]">25</span>
})

<span class="hljs-comment" node="[object Object]">// Mensagem Interna 2 (LocacaoComponent → ProdutoComponent)</span>
<span class="hljs-title function_" node="[object Object]">verificarDisponibilidade</span>(idProduto=<span class="hljs-number" node="[object Object]">1</span>, tipo=<span class="hljs-string" node="[object Object]">'vehicle'</span>)
<span class="hljs-comment" node="[object Object]">// Resposta: true | false</span>

<span class="hljs-comment" node="[object Object]">// Mensagem Interna 3 (LocacaoComponent → ProdutoComponent)</span>
<span class="hljs-title function_" node="[object Object]">obterDetalhesProduto</span>(idProduto=<span class="hljs-number" node="[object Object]">1</span>, tipo=<span class="hljs-string" node="[object Object]">'vehicle'</span>)
<span class="hljs-comment" node="[object Object]">// Resposta: { id, name, daily_price, status, ... }</span>

<span class="hljs-comment" node="[object Object]">// Mensagem Interna 4 (LocacaoComponent → RentalModel)</span>
<span class="hljs-title function_" node="[object Object]">registrarLocacao</span>({
  <span class="hljs-attr" node="[object Object]">user_id</span>: userId,
  <span class="hljs-attr" node="[object Object]">vehicle_id</span>: <span class="hljs-number" node="[object Object]">1</span>,
  <span class="hljs-attr" node="[object Object]">electronic_id</span>: <span class="hljs-literal" node="[object Object]">null</span>,
  <span class="hljs-attr" node="[object Object]">rental_type</span>: <span class="hljs-string" node="[object Object]">'vehicle'</span>,
  <span class="hljs-attr" node="[object Object]">start_date</span>: <span class="hljs-string" node="[object Object]">'2026-03-20'</span>,
  <span class="hljs-attr" node="[object Object]">end_date</span>: <span class="hljs-string" node="[object Object]">'2026-03-22'</span>,
  <span class="hljs-attr" node="[object Object]">total_days</span>: <span class="hljs-number" node="[object Object]">2</span>,
  <span class="hljs-attr" node="[object Object]">daily_rate</span>: <span class="hljs-number" node="[object Object]">100</span>,
  <span class="hljs-attr" node="[object Object]">total_price</span>: <span class="hljs-number" node="[object Object]">200</span>,
  <span class="hljs-attr" node="[object Object]">insurance_selected</span>: <span class="hljs-literal" node="[object Object]">true</span>,
  <span class="hljs-attr" node="[object Object]">insurance_price</span>: <span class="hljs-number" node="[object Object]">50</span>,    <span class="hljs-comment" node="[object Object]">// 25 × 2 dias</span>
  <span class="hljs-attr" node="[object Object]">final_total</span>: <span class="hljs-number" node="[object Object]">250</span>
})

<span class="hljs-comment" node="[object Object]">// Resposta de Saída (Route → Cliente)</span>
{
  <span class="hljs-string" node="[object Object]">"message"</span>: <span class="hljs-string" node="[object Object]">"Locação criada"</span>,
  <span class="hljs-string" node="[object Object]">"rental"</span>: {
    <span class="hljs-string" node="[object Object]">"id"</span>: <span class="hljs-number" node="[object Object]">42</span>,
    <span class="hljs-string" node="[object Object]">"user_id"</span>: userId,
    <span class="hljs-string" node="[object Object]">"vehicle_id"</span>: <span class="hljs-number" node="[object Object]">1</span>,
    <span class="hljs-string" node="[object Object]">"status"</span>: <span class="hljs-string" node="[object Object]">"pending"</span>,
    <span class="hljs-string" node="[object Object]">"payment_status"</span>: <span class="hljs-string" node="[object Object]">"pending"</span>,
    <span class="hljs-string" node="[object Object]">"final_total"</span>: <span class="hljs-number" node="[object Object]">250</span>,
    ...
  }
}
</code></pre></div></figure>
<h4><strong>4.2 Processar Pagamento</strong></h4>
<figure class="CodeBlock-module__container___ry3V CodeBlock-module__immersive__Gmg6o" aria-labelledby="_r_jd_"><div class="CodeBlock-module__header__tJzrz"><span style="background-color: rgb(241, 224, 90);" class="LanguageDot-module__languageDot__WZEoH"></span><span id="_r_jd_" class="CodeBlock-module__languageName__iQIeg">JavaScript</span></div><div class="CodeBlock-module__copyContainer__eNjNy"><div class="CodeBlock-module__copyContent__qV51h"></div></div><div class="CodeBlock-module__codeContainer___2Otq"><pre class="CodeBlock-module__code__N23o9" tabindex="0"><code class=""><span class="hljs-comment" node="[object Object]">// Mensagem de Entrada (Cliente → Route)</span>
{
  <span class="hljs-string" node="[object Object]">"cardToken"</span>: <span class="hljs-string" node="[object Object]">"tok_visa_123"</span>,
  <span class="hljs-string" node="[object Object]">"amount"</span>: <span class="hljs-number" node="[object Object]">250</span>
}

<span class="hljs-comment" node="[object Object]">// Mensagem Interna 1 (Route → PagamentoComponent)</span>
<span class="hljs-title function_" node="[object Object]">processarPagamento</span>(idLocacao=<span class="hljs-number" node="[object Object]">42</span>, {
  <span class="hljs-attr" node="[object Object]">cardToken</span>: <span class="hljs-string" node="[object Object]">"tok_visa_123"</span>,
  <span class="hljs-attr" node="[object Object]">amount</span>: <span class="hljs-number" node="[object Object]">250</span>
})

<span class="hljs-comment" node="[object Object]">// Mensagem Interna 2 (PagamentoComponent → LocacaoComponent)</span>
<span class="hljs-title function_" node="[object Object]">buscarLocacao</span>(idLocacao=<span class="hljs-number" node="[object Object]">42</span>)
<span class="hljs-comment" node="[object Object]">// Resposta: { id: 42, status, payment_status, final_total, ... }</span>

<span class="hljs-comment" node="[object Object]">// Validações (PagamentoComponent)</span>
✓ locacao != <span class="hljs-literal" node="[object Object]">null</span>
✓ locacao.<span class="hljs-property" node="[object Object]">status</span> !== <span class="hljs-string" node="[object Object]">'cancelled'</span>
✓ locacao.<span class="hljs-property" node="[object Object]">payment_status</span> !== <span class="hljs-string" node="[object Object]">'confirmed'</span>

<span class="hljs-comment" node="[object Object]">// Mensagem Interna 3 (PagamentoComponent → LocacaoComponent)</span>
<span class="hljs-title function_" node="[object Object]">atualizarPagamento</span>(idTransacao=<span class="hljs-number" node="[object Object]">42</span>, paymentStatus=<span class="hljs-string" node="[object Object]">'confirmed'</span>)

<span class="hljs-comment" node="[object Object]">// Mensagem Interna 4 (LocacaoComponent → RentalModel)</span>
<span class="hljs-title function_" node="[object Object]">updatePaymentStatus</span>(idLocacao=<span class="hljs-number" node="[object Object]">42</span>, <span class="hljs-string" node="[object Object]">'confirmed'</span>)

<span class="hljs-comment" node="[object Object]">// Resposta de Saída (Route → Cliente)</span>
{
  <span class="hljs-string" node="[object Object]">"message"</span>: <span class="hljs-string" node="[object Object]">"Pagamento ok"</span>,
  <span class="hljs-string" node="[object Object]">"rental"</span>: {
    <span class="hljs-string" node="[object Object]">"id"</span>: <span class="hljs-number" node="[object Object]">42</span>,
    <span class="hljs-string" node="[object Object]">"payment_status"</span>: <span class="hljs-string" node="[object Object]">"confirmed"</span>,
    <span class="hljs-string" node="[object Object]">"final_total"</span>: <span class="hljs-number" node="[object Object]">250</span>,
    ...
  }
}
</code></pre></div></figure>
<hr>
<h3>5. <strong>Vantagens da Orquestração Adotada</strong></h3>

Vantagem | Aplicação
-- | --
Visibilidade do Fluxo | Todo o fluxo de negócio está centralizado em LocacaoComponent
Facilidade de Manutenção | Mudanças no fluxo requerem alterações em um único lugar
Decisões Centralizadas | Validações e condições lógicas ocorrem no orquestrador
Testabilidade | Fácil injetar mocks de ProdutoService e SeguroService
Baixo Acoplamento | Componentes conhecem apenas as interfaces, não as implementações
Reusabilidade | ProdutoComponent pode ser reutilizado por outros orquestradores
Escalabilidade | Novos componentes podem ser adicionados sem quebrar existentes

<!--EndFragment-->
</body>
</html>
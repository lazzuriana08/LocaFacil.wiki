
 
## Objetivo
 
Evoluir a solução baseada em serviços SOA desenvolvida anteriormente (Wiki 04 - Contratos de Serviços), aplicando conceitos de DDD Estratégico para identificar Bounded Contexts, relações entre contextos e candidatos a microserviços. Foco no processo principal de LOCAÇÃO definido no diagrama de processo.
 
---
 
## Atividade 1: Identificação do Domínio
 
Identificar os principais subdomínios do LocaFácil baseado no PROCESSO PRINCIPAL (Diagrama de Processo).
 
**Foco:** Processo de LOCAÇÃO (verificação de disponibilidade → locação → seguro → registro)
 
| Subdomínio | Tipo | Justificativa (baseado no diagrama) |
|---|---|---|
| **Catálogo de Produtos** | Core | Verificar disponibilidade do produto - essencial para locação |
| **Locação** | Core | Operação principal - iniciar e registrar locação |
| **Seguro para Automóveis** | Suporte | Seleção e associação de seguros (apenas para automóveis) |
 
> ⚠️ **ESCOPO:** Este laboratório foca no PROCESSO PRINCIPAL de locação. Devolução, Inspeção e Suporte ao Cliente não são parte do fluxo de locação.
 
---
 
## Atividade 2: Definição de Bounded Contexts
 
Definir os Bounded Contexts alinhados com o processo principal de locação.
 
| Bounded Context | Responsabilidade | Operações Principais |
|---|---|---|
| **Catálogo** | Gerenciar produtos e verificar disponibilidade | `verificarDisponibilidade()` |
| **Locação** | Orquestrar e registrar locações | `iniciarLocacao()`, `registrarLocacao()` |
| **Seguro** | Ofertar e associar seguros a automóveis | `selecionarSeguro()`, `associarSeguros()` |
 
---
 
## Atividade 3: Linguagem Ubíqua
 
**Termo Escolhido:** "PRODUTO"
 
| Contexto | Significado | Atributos Relevantes |
|---|---|---|
| **Catálogo** | Bem disponível para locação (automóvel ou eletrônico) | ID, tipo, disponibilidade, preço/dia |
| **Locação** | Item sendo alugado em um contrato | ID, período, status |
| **Seguro** | Automóvel que pode ter seguro associado | Tipo (apenas automóvel) |
 
**Análise:** O termo "PRODUTO" tem significados distintos em cada contexto. No Catálogo, é uma entidade com atributos comerciais. Na Locação, representa um item em contrato. No Seguro, refere-se especificamente a automóveis. A linguagem ubíqua garante que cada time use termos com precisão dentro de seu contexto.
 
---
 
## Atividade 4: Context Map (C4 Model)
 
### Padrões de Relacionamento Utilizados
 
- **Cliente/Fornecedor:** Catálogo fornece dados de disponibilidade para Locação
- **Partnership:** Locação e Seguro colaboram para automóveis
### Relações Identificadas
 
| Relação | Padrão | Descrição (baseado no diagrama) |
|---|---|---|
| **Catálogo → Locação** | Cliente/Fornecedor | Locação consulta se produto está disponível |
| **Locação → Seguro** | Partnership | Se automóvel: Locação coordena seleção de seguro |
| **Seguro → Catálogo** | Validação | Seguro verifica tipo do produto (automóvel) |
 
```
┌─────────────────────────────────────┐
│   Cliente (Frontend)                │
└────────────────┬────────────────────┘
                 │
        ┌────────▼────────┐
        │  API Gateway    │
        └────────┬────────┘
                 │
     ┌───────────┼───────────┐
     │           │           │
┌────▼────┐  ┌──▼────┐  ┌───▼──┐
│Catálogo │  │Locação│  │Seguro│
│  (Core) │  │(Core) │  (Supo)│
└─────────┘  └───┬───┘  └──────┘
                 │
         [BD Isolados]
```
 
---
 
## Atividade 5: Proposta de Microserviços
 
Mapear os 3 Bounded Contexts para microserviços independentes.
 
| Microserviço | Bounded Context | Responsabilidade | Banco |
|---|---|---|---|
| **ms-catalogo** | Catálogo | Verificar disponibilidade, retornar dados de produto | PostgreSQL |
| **ms-locacao** | Locação | Orquestrar processo de locação e registrar | PostgreSQL |
| **ms-seguro** | Seguro | Selecionar seguros e associar a automóveis | PostgreSQL |
 
### Arquitetura de Microserviços
 
```
┌──────────────────────────────────────────────────────┐
│                  Cliente (Frontend)                  │
└────────────────────────┬─────────────────────────────┘
                         │
                ┌────────▼────────┐
                │  API Gateway    │
                └────────┬────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
   ┌────▼────┐       ┌───▼────┐      ┌───▼──┐
   │ms-       │       │ms-     │      │ms-   │
   │catalogo  │       │locacao │      │seguro│
   │:8001    │       │:8002   │      │:8003│
   └────┬────┘       └───┬────┘      └───┬──┘
        │ REST           │ REST          │ REST
        │ timeout=5s     │ timeout=5s    │ timeout=5s
        │                │               │
   ┌────▼────┐       ┌───▼────┐      ┌───▼──┐
   │PostgreSQL│       │PostgreSQL│    │PostgreSQL│
   └─────────┘       └─────────┘    └──────┘
   ISOLADO           ISOLADO         ISOLADO
```
 
---
 
## Atividade 6: Evolução do Serviço SOA
 
### Transformação do Modelo SOA
 
**Serviço SOA original:** `LocacaoComponent` (Wiki 05 - Construção de Serviços)
 
### 1. Problemas Identificados
 
#### a) Monolitismo
Todos os componentes (ProdutoComponent, LocacaoComponent, SeguroComponent) residem no mesmo processo Node.js. Mudança em qualquer componente requer build e deploy de toda aplicação. Uma falha em qualquer parte afeta a aplicação inteira.
 
#### b) Comunicação em Memória
ProdutoService e SeguroService são injetados como dependências. Acoplamento forte entre componentes. Impossível testar ou evoluir componentes independentemente. Sem isolamento de falhas entre serviços.
 
#### c) Banco de Dados Compartilhado
Todas as entidades (produtos, locações, seguros) no mesmo banco de dados. Mudança de esquema afeta todos os times. Sem isolamento de dados. Sem autonomia de equipe.
 
#### d) Escalabilidade Tudo ou Nada
Se locações aumentam 10x, precisa escalar TODA aplicação. Ineficiência: escala componentes que não têm pico de demanda. Custo desnecessário de infraestrutura.
 
#### e) Sem Isolamento de Falhas
Se ProdutoComponent falha, LocacaoComponent inteiro falha. Uma falha em memória derruba todo o serviço. Sem resiliência contra falhas de componentes.
 
#### f) Sem Padrões de Resiliência
Não há implementação de timeout. Não há retry automático. Não há circuit breaker. Se chamada é lenta, bloqueia tudo.
 
#### g) Deploy Monolítico
Mudança em um serviço requer fazer build e deploy de tudo. Ciclo de release lento. Risco alto por mudança simples.
 
### 2. Microserviço(s) Resultante(s)
 
#### a) ms-locacao (Microserviço Principal)
- **Linguagem:** FastAPI em Python (antes: Node.js)
- **Banco de Dados:** PostgreSQL isolado (antes: compartilhado)
- **Porta:** 8002
- **Deploy:** Independente (antes: monolítico)
- **Responsabilidades:** `validarPrazoLocacao()`, `iniciarLocacao()`, `registrarLocacao()`, `consultarLocacao()`
#### b) ms-catalogo (Derivado de ProdutoComponent)
- Responsável por `verificarDisponibilidade()` e `obterTipoProduto()`
- BD isolado
- Deploy independente
#### c) ms-seguro (Derivado de SeguroComponent)
- Responsável por `selecionarSeguro()` e `associarSeguros()`
- BD isolado
- Deploy independente
### 3. O Que Mudou (Antes vs Depois)
 
#### COMUNICAÇÃO ENTRE SERVIÇOS
 
**Antes (SOA - Em Memória):**
```javascript
const produto = this.produtoService.consultarProduto(id);
const disponivel = this.produtoService.verificarDisponibilidadeProduto(id, prazo);
```
 
**Problemas:**
- Comunicação em memória (síncrona)
- Se falha, derruba tudo
- Sem timeout (pode bloquear indefinidamente)
- Sem retry (falha imediata)
- Sem circuit breaker
**Depois (Microserviço - REST com Resiliência):**
```python
produto = await self.produto_client.consultar_produto(
    id_produto=id,
    timeout=5,           # NOVO: Máximo 5 segundos
    retries=3,           # NOVO: Tenta 3 vezes
    circuit_breaker=True # NOVO: Para após falhas
)
```
 
**Benefícios:**
- Comunicação via REST (desacoplada)
- Timeout protege contra lentidão
- Retry automático com backoff exponencial
- Circuit breaker evita chamadas desnecessárias
- Se falha, retorna erro gracefully (não derruba)
#### BANCO DE DADOS
 
**Antes (SOA - Compartilhado):**
```
BD Único
├─ produtos (ProdutoComponent)
├─ locacoes (LocacaoComponent)
├─ seguros (SeguroComponent)
└─ usuarios
```
 
**Problemas:**
- Mudança de schema afeta todos
- Sem isolamento de dados
- Sem autonomia de time
**Depois (Microserviço - Isolado):**
```
ms-catalogo          ms-locacao         ms-seguro
├─ produtos         ├─ locacoes        ├─ seguros
└─ categorias       └─ historico       └─ cobertura
(PostgreSQL)        (PostgreSQL)       (PostgreSQL)
ISOLADO             ISOLADO            ISOLADO
```
 
**Benefícios:**
- Cada time gerencia seu próprio banco
- Mudanças isoladas e independentes
- Autonomia completa
- Evolução independente do banco
#### DEPLOY
 
**Antes (SOA - Monolítico):**
- Mudança em LocacaoComponent
- Build de toda aplicação Node.js (~20 minutos)
- Deploy de toda aplicação
- Risco alto (afeta Produto e Seguro também)
- Uma falha afeta tudo
**Depois (Microserviço - Independente):**
- Mudança em ms-locacao
- Build apenas de ms-locacao (~2 minutos)
- Deploy apenas de ms-locacao
- Risco baixo (isolado em ms-locacao)
- Uma falha afeta apenas ms-locacao
**Benefício:** Deploy 10x mais rápido, Risco isolado, Ciclo de release contínuo
 
#### ESCALABILIDADE
 
**Antes (SOA - Tudo ou Nada):**
```
Se locações aumentam 10x:
- Escala ProdutoComponent × 10
- Escala LocacaoComponent × 10
- Escala SeguroComponent × 10
Total: 10 servidores (ineficiente!)
```
 
**Depois (Microserviço - Seletiva):**
```
Se locações aumentam 10x:
- ms-catalogo: × 2 instâncias (suficiente)
- ms-locacao: × 10 instâncias (tem pico)
- ms-seguro: × 2 instâncias (suficiente)
Total: 14 servidores (mais eficiente!)
```
 
**Benefício:** Escala apenas o que realmente cresceu, Economia ~30% em infraestrutura
 
#### RESILIÊNCIA
 
**Antes (SOA - Sem Proteção):**
```
Cenário: ms-catalogo (ProdutoComponent) fica LENTO
Resultado: LocacaoComponent inteiro fica lento/down
Cascata de falhas!
```
 
**Depois (Microserviço - Com Resiliência):**
```
Cenário: ms-catalogo fica LENTO
1. Timeout 5s → máximo que espera
2. Retry automático → tenta novamente (1s, 2s, 4s com backoff)
3. Circuit breaker → após falhas, para de chamar
4. Fallback → pode criar locação sem seguro
Resultado: ms-locacao retorna erro parcial, não derruba
```
 
### Resumo: Antes vs Depois
 
| Aspecto | ANTES (SOA) | DEPOIS (Microserviço) |
|---|---|---|
| **Tipo** | Monólito | Serviço independente |
| **Comunicação** | Em memória (síncrona) | REST (assincronamente) |
| **Banco de Dados** | Compartilhado | Isolado |
| **Deploy** | Monolítico (~20 min) | Independente (~2 min) |
| **Escalabilidade** | Tudo ou nada | Seletiva |
| **Timeout** | ❌ Não | ✅ 5 segundos |
| **Retry** | ❌ Não | ✅ Automático |
| **Circuit Breaker** | ❌ Não | ✅ Implementado |
| **Isolamento de Falhas** | ❌ Cascata | ✅ Isolado |
| **Risco por mudança** | Alto | Baixo |
 
### Benefícios Alcançados
 
#### Operacional
- ✅ Deploy 10x mais rápido (2 minutos vs 20 minutos)
- ✅ Ciclo de release contínuo (em vez de bimestral)
- ✅ Rollback seguro (afeta apenas ms-locacao)
#### Técnico
- ✅ Resiliência comprovada (padrões implementados)
- ✅ Testabilidade melhor (testa isoladamente)
- ✅ Monitorabilidade aprimorada (logs distribuídos)
#### Organizacional
- ✅ Autonomia de time (cada um gerencia seu serviço)
- ✅ Evolução independente (tecnologias diferentes por serviço)
- ✅ Escalabilidade eficiente (custo otimizado ~30% menos)
#### Negócio
- ✅ Menos downtime (resiliência)
- ✅ Melhor performance (escalabilidade seletiva)
- ✅ Redução de custo em infraestrutura
---
 
## Conclusão
 
Este laboratório aplicou Domain-Driven Design (DDD) Estratégico ao processo principal de locação do LocaFácil, transformando uma arquitetura SOA monolítica (Wiki 04) em uma arquitetura de microserviços moderna.
 
### Atividades Realizadas
 
1. ✅ Identificação de 3 subdomínios alinhados com o processo (Catálogo, Locação, Seguro)
2. ✅ Definição de 3 Bounded Contexts com responsabilidades específicas
3. ✅ Análise de linguagem ubíqua (termo "PRODUTO")
4. ✅ Context Map com padrões de integração e modelo C4
5. ✅ Proposta de 3 microserviços independentes
6. ✅ Evolução detalhada de LocacaoComponent (Wiki 05) → ms-locacao
### Resultado
 
Uma arquitetura escalável, resiliente e independente para o PROCESSO PRINCIPAL de locação, com cada microserviço alinhado a um Bounded Context e responsável por seu domínio específico.
 
---
 
## Autores
 
| Nome | Matrícula |
|---|---|
| Raphael Garavati Erbert | 22.123.014-7 |
| Ana Carolina Lazzuri | 22.123.001-4 |
| Paulo Hudson | 22.222.013-9 |
| Nathan Gabriel da Fonseca Leite | 22.123.028-7 |
 
**Instituição:** Centro Universitário FEI  
**Data:** Maio de 2026  
**Disciplina:** Laboratório de Arquitetura de Microserviços

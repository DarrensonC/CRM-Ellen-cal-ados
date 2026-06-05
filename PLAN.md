# PLAN.md — CRM DC Mídias: Loja Ellen Calçados

**Projeto:** CRM de Atendimento — Loja Ellen Calçados
**Desenvolvido por:** DC Mídias (darrenson@dcmidias.com.br)
**Stack:** Next.js · Supabase · Vercel · TypeScript · Tailwind CSS
**Início:** 2026-04-17

---

## LEGENDA DE STATUS

| Símbolo | Significado  |
|---------|--------------|
| ⬜      | Não iniciado |
| 🔄      | Em andamento |
| ✅      | Concluído    |
| 🚫      | Bloqueado    |

---

## ESTRATÉGIA DE DESENVOLVIMENTO

> **Abordagem:** Estrutura visual primeiro, integração depois.
>
> Criar toda a UI com dados mockados, validar layout e fluxos,
> e só então conectar Supabase, Auth e Realtime.
> Isso permite iterar rápido na interface sem depender de configuração de banco.

---

## VISÃO GERAL DOS MILESTONES

| #  | Milestone                        | Status | Depende de | Entrega principal                                    |
|----|----------------------------------|--------|------------|------------------------------------------------------|
| M1 | Fundação — Projeto + Layout      | ✅     | —          | Projeto rodando com layout base e rotas              |
| M2 | Kanban Core                      | ✅     | M1         | Kanban visual com cards, drag-and-drop e alertas     |
| M3 | Operação da Vendedora            | ✅     | M2         | Painel do lead, observações, follow-ups, calendário  |
| M4 | Dashboard Gerencial              | ✅     | M2         | Indicadores em tempo real para gestão                |
| M5 | Auth + Banco (Supabase)          | 🔄     | M1         | Login funcional, RLS, dados reais no lugar dos mocks |
| M6 | Automações                       | ⬜     | M2, M5     | Movimentação automática, notificações, lembretes     |
| M7 | Integrações (WhatsApp/Instagram) | ⬜     | M5         | Leads criados automaticamente via webhook            |
| M8 | Polimento e Deploy Final         | ⬜     | M1–M7      | Sistema em produção, responsivo, testado             |

---

---

## MILESTONE 1 — Fundação: Projeto + Layout Base

> **Objetivo:** Projeto Next.js configurado, rodando localmente, com layout responsivo e navegação por perfil.
>
> **Entrega:** Abrir `localhost:3000` e ver o layout com sidebar, header e rotas funcionando.

---

### 1.1 Setup do Projeto

| #   | Tarefa                                                         | Status |
|-----|----------------------------------------------------------------|--------|
| 1.1a | Criar projeto Next.js com App Router e TypeScript             | ✅     |
| 1.1b | Configurar Tailwind CSS                                      | ✅     |
| 1.1c | Criar estrutura de pastas conforme CLAUDE.md                 | ✅     |
| 1.1d | Configurar ESLint e Prettier                                 | ✅     |
| 1.1e | Criar `.env.local` com placeholders das variáveis do Supabase | ✅     |

**Estrutura de pastas alvo:**

```
/app
  /dashboard         → dashboard gerencial (Agência + Dona da Loja)
  /kanban            → painel Kanban principal
  /calendar          → calendário de follow-ups
  /leads/[id]        → painel de detalhes do lead
  /settings          → configurações (Agência)
  /auth              → login / logout

/components
  /kanban            → KanbanBoard, KanbanColumn, LeadCard
  /dashboard         → charts, métricas, indicadores
  /ui                → componentes genéricos reutilizáveis

/lib
  /supabase          → client, server, tipos gerados
  /actions           → Server Actions por domínio
  /hooks             → hooks React customizados
  /mock-data         → dados fictícios para desenvolvimento

/types
  index.ts           → tipos globais do domínio
```

---

### 1.2 Tipos TypeScript (Domínio)

| #   | Tarefa                                                          | Status |
|-----|-----------------------------------------------------------------|--------|
| 1.2a | Criar tipo `User` com roles: `agency`, `owner`, `seller`      | ✅     |
| 1.2b | Criar tipo `Lead` com canal, status, timestamps, funnel_stage | ✅     |
| 1.2c | Criar tipo `LeadNote` com conteúdo, valor, timestamps         | ✅     |
| 1.2d | Criar tipo `LeadHistory` com from_stage, to_stage, timestamps | ✅     |
| 1.2e | Criar tipo `Followup` com data, hora, observação, done        | ✅     |
| 1.2f | Criar enum/constantes para `FunnelStage` (8 etapas)           | ✅     |
| 1.2g | Criar enum/constantes para `Channel` (whatsapp, instagram, messenger) | ✅ |
| 1.2h | Criar enum/constantes para `UserRole` (agency, owner, seller) | ✅     |

---

### 1.3 Dados Mockados

| #   | Tarefa                                                       | Status |
|-----|--------------------------------------------------------------|--------|
| 1.3a | Criar array de leads fictícios (15–20 leads variados)       | ✅     |
| 1.3b | Distribuir leads pelas 8 colunas do funil                   | ✅     |
| 1.3c | Incluir leads com diferentes tempos de espera (verde/amarelo/vermelho) | ✅ |
| 1.3d | Criar usuários fictícios dos 3 perfis                       | ✅     |
| 1.3e | Criar notas e follow-ups fictícios para alguns leads        | ✅     |

---

### 1.4 Layout Base

| #   | Tarefa                                                          | Status |
|-----|-----------------------------------------------------------------|--------|
| 1.4a | Criar layout raiz (`/app/layout.tsx`) com sidebar + conteúdo  | ✅     |
| 1.4b | Sidebar com navegação — itens variam conforme perfil do usuário | ✅   |
| 1.4c | Header com nome do usuário e botão de logout                  | ✅     |
| 1.4d | Página inicial redireciona para rota correta por perfil       | ✅     |
| 1.4e | Layout responsivo — sidebar colapsa em mobile (hambúrguer)    | ✅     |
| 1.4f | Criar páginas placeholder para cada rota                      | ✅     |

**Navegação por perfil:**

| Rota         | Agência | Dona da Loja | Vendedora |
|--------------|---------|--------------|-----------|
| `/dashboard` | ✅      | ✅           | ❌        |
| `/kanban`    | ✅      | ✅           | ✅        |
| `/calendar`  | ✅      | ❌           | ✅        |
| `/settings`  | ✅      | ❌           | ❌        |

**Redirecionamento após login:**
- `agency` → `/dashboard`
- `owner` → `/dashboard`
- `seller` → `/kanban`

---

### 1.5 Identidade Visual — Paleta DC Mídias

| #    | Tarefa                                                                         | Status |
|------|--------------------------------------------------------------------------------|--------|
| 1.5a | Definir tokens CSS da paleta DC Mídias em `globals.css`                       | ✅     |
| 1.5b | Sidebar: fundo Soft Black (#131313), item ativo Damask (#E13F26)              | ✅     |
| 1.5c | Header: badges por perfil em Damask/Orange, bordas em Light Grey              | ✅     |
| 1.5d | DevUserSwitcher: pill por perfil (Damask / Orange / Soft Black)               | ✅     |
| 1.5e | Páginas placeholder: acentos em Damask e Orange, sem azul/índigo avulso       | ✅     |
| 1.5f | Animação `pulse-urgent` em `globals.css` para cards urgentes (preparação M2)  | ✅     |
| 1.5g | Vendedora renomeada de "Carla" para "Giseli" nos dados mock                   | ✅     |

---

**Critério de conclusão do M1:**
Projeto roda localmente. Layout base aparece com sidebar, header e navegação. Tipos TypeScript definidos. Dados mockados prontos. Páginas placeholder criadas para todas as rotas. Identidade visual DC Mídias aplicada em todos os componentes.

**Concluído em:** 2026-04-17 | Branch: `feature/design-dc-midias`

---

**Critério de conclusão do M2:** ✅ Kanban carrega com leads mockados em cada coluna. Cards exibem nome, canal com ícone e cor, tempo de espera em tempo real, faixa de valor e badge de follow-up. Drag-and-drop funciona (desktop e mobile touch via @hello-pangea/dnd). Cards mudam de cor conforme o tempo: verde (<1h), amarelo (1–3h), vermelho pulsante (>3h). Painel lateral (LeadDrawer) abre ao clicar no card com dados completos, histórico de movimentações, observações e follow-ups.

**Concluído em:** 2026-04-17 | Branch: `feature/kanban-core`

---

---

## MILESTONE 2 — Kanban Core

> **Objetivo:** Painel Kanban visual funcionando com cards de leads, colunas do funil, drag-and-drop e alertas visuais.
>
> **Entrega:** A vendedora vê os leads organizados no funil, move cards entre colunas, e cards mudam de cor conforme o tempo de espera.

---

### 2.1 Estrutura do Kanban

| #   | Tarefa                                                             | Status |
|-----|--------------------------------------------------------------------|--------|
| 2.1a | Criar página `/kanban` com componente `KanbanBoard`              | ✅     |
| 2.1b | Criar componente `KanbanColumn` — etapa do funil + contador      | ✅     |
| 2.1c | Renderizar as 8 colunas com dados mockados                       | ✅     |
| 2.1d | Scroll horizontal no Kanban para funcionar no mobile             | ✅     |

**Colunas do funil:**

| # | Etapa           | Descrição                                          |
|---|-----------------|-----------------------------------------------------|
| 1 | Entrada do Lead | Lead acabou de chegar — ainda não foi atendido      |
| 2 | Lead Atendido   | Vendedora respondeu pela primeira vez               |
| 3 | Follow-up 1     | Cliente não retornou em 24h após atendimento        |
| 4 | Follow-up 2     | Segunda tentativa de recontato                      |
| 5 | Follow-up 3     | Terceira tentativa de recontato                     |
| 6 | Perdido         | Lead não respondeu após 3 follow-ups ou desistiu    |
| 7 | Fechado         | Venda realizada                                     |
| 8 | Veio à Loja     | Cliente compareceu fisicamente à loja               |

---

### 2.2 Cards de Lead

| #   | Tarefa                                                              | Status |
|-----|---------------------------------------------------------------------|--------|
| 2.2a | Criar componente `LeadCard` com nome, canal, timestamp e badge    | ✅     |
| 2.2b | Ícone do canal de origem (WhatsApp / Instagram / Messenger)       | ✅     |
| 2.2c | Contador de tempo em espera (atualiza em tempo real no cliente)    | ✅     |
| 2.2d | Badge da etapa atual do funil                                     | ✅     |
| 2.2e | Faixa de valor resumida no card (se houver)                       | ✅     |
| 2.2f | Badge de follow-up agendado no card (se houver)                   | ✅     |

---

### 2.3 Sistema de Cores por Tempo de Espera

| #   | Tarefa                                                            | Status |
|-----|-------------------------------------------------------------------|--------|
| 2.3a | Card `verde` → menos de 1h sem resposta                         | ✅     |
| 2.3b | Card `amarelo` → entre 1h e 3h sem resposta                     | ✅     |
| 2.3c | Card `vermelho pulsante` → mais de 3h sem resposta              | ✅     |
| 2.3d | Criar animação CSS de pulso para o card vermelho                 | ✅     |
| 2.3e | Cores atualizam automaticamente sem recarregar a página          | ✅     |

---

### 2.4 Drag-and-Drop

| #   | Tarefa                                                                | Status |
|-----|-----------------------------------------------------------------------|--------|
| 2.4a | Instalar e configurar `@hello-pangea/dnd` ou `dnd-kit`              | ✅     |
| 2.4b | Permitir arrastar card de uma coluna para outra                      | ✅     |
| 2.4c | Ao soltar, atualizar `funnel_stage` do lead (estado local por agora) | ✅     |
| 2.4d | Registrar movimentação no histórico local (mock `lead_history`)      | ✅     |
| 2.4e | Drag-and-drop funcional no mobile (touch)                            | ✅     |

---

### 2.5 Painel Lateral de Detalhes do Lead

| #   | Tarefa                                                           | Status |
|-----|------------------------------------------------------------------|--------|
| 2.5a | Ao clicar no card, abrir painel lateral (`Sheet` / `Drawer`)   | ✅     |
| 2.5b | Exibir: nome, canal, data/hora de entrada, etapa atual         | ✅     |
| 2.5c | Exibir histórico de movimentações (log com timestamps)          | ✅     |
| 2.5d | Exibir observações registradas (placeholder para M3)            | ✅     |
| 2.5e | Exibir follow-ups agendados (placeholder para M3)               | ✅     |
| 2.5f | Botão para fechar o painel                                      | ✅     |
| 2.5g | Painel abre em tela cheia no mobile                             | ✅     |

---

**Critério de conclusão do M2:**
Kanban carrega com leads mockados em cada coluna. Cards exibem informações corretas com ícones de canal. Drag-and-drop funciona (desktop e mobile). Cards mudam de cor conforme o tempo de espera. Alerta vermelho pulsante aparece nos leads com mais de 3h. Painel lateral abre ao clicar no card.

---

---

## MILESTONE 3 — Operação da Vendedora

> **Objetivo:** A vendedora consegue registrar todas as informações de um lead e agendar follow-ups.
>
> **Entrega:** Funil operável de ponta a ponta — observações, faixa de valor, follow-ups e histórico.

---

### 3.1 Registro de Observações

| #   | Tarefa                                                             | Status |
|-----|--------------------------------------------------------------------|--------|
| 3.1a | Campo de texto no painel lateral para nova observação             | ✅     |
| 3.1b | Salvar observação no estado local (mock)                          | ✅     |
| 3.1c | Exibir histórico de observações em ordem cronológica              | ✅     |
| 3.1d | Exibir nome da vendedora e timestamp em cada observação           | ✅     |

---

### 3.2 Faixa de Valor

| #   | Tarefa                                                         | Status |
|-----|----------------------------------------------------------------|--------|
| 3.2a | Campo `faixa de valor de interesse` editável no painel        | ✅     |
| 3.2b | Valor aparece resumido no `LeadCard` no Kanban                | ✅     |

---

### 3.3 Calendário de Follow-ups

| #   | Tarefa                                                              | Status |
|-----|---------------------------------------------------------------------|--------|
| 3.3a | Criar página `/calendar`                                           | ✅     |
| 3.3b | Instalar e configurar biblioteca de calendário (react-day-picker) | ✅     |
| 3.3c | Botão "Agendar Follow-up" no painel lateral do lead                | ✅     |
| 3.3d | Formulário de agendamento: data, hora e observação opcional        | ✅     |
| 3.3e | Follow-up agendado aparece no calendário                           | ✅     |
| 3.3f | Follow-up agendado aparece como badge no `LeadCard`                | ✅     |
| 3.3g | Vendedora pode marcar follow-up como feito (`done = true`)        | ✅     |
| 3.3h | Calendário funcional no mobile                                     | ✅     |

---

### 3.4 Histórico de Movimentações

| #   | Tarefa                                                                    | Status |
|-----|---------------------------------------------------------------------------|--------|
| 3.4a | Exibir no painel lateral o histórico completo de movimentações           | ✅     |
| 3.4b | Cada linha mostra: `de → para` + usuário + data/hora                    | ✅     |

---

**Critério de conclusão do M3:** ✅ Vendedora consegue registrar observação, definir faixa de valor, agendar follow-up no calendário e visualizar o histórico completo do lead. Tudo funciona com dados locais (mock).

**Concluído em:** 2026-04-18 | Branch: `feature/seller-operations`

---

---

## MILESTONE 4 — Dashboard Gerencial

> **Objetivo:** A dona da loja e a agência acompanham o desempenho do atendimento com dados visuais.
>
> **Entrega:** Dashboard com indicadores acionáveis para tomada de decisão.

---

### 4.1 Estrutura da Página

| #   | Tarefa                                                           | Status |
|-----|------------------------------------------------------------------|--------|
| 4.1a | Criar página `/dashboard` (acesso: agency + owner)             | ✅     |
| 4.1b | Layout de grid responsivo para os cards de métricas             | ✅     |
| 4.1c | Design inspirado no Linear: dados densos, tipografia limpa     | ✅     |

---

### 4.2 Indicadores

| #   | Tarefa                                                                      | Status |
|-----|-----------------------------------------------------------------------------|--------|
| 4.2a | Total de leads por canal (WhatsApp / Instagram / Messenger)                | ✅     |
| 4.2b | Tempo médio de primeira resposta (em horas)                                | ✅     |
| 4.2c | Leads por etapa do funil (contagem por coluna)                             | ✅     |
| 4.2d | Taxa de conversão — `Fechado / Total de leads` em percentual               | ✅     |
| 4.2e | Leads que vieram à loja (total na coluna "Veio à Loja")                    | ✅     |
| 4.2f | Leads perdidos no período (total na coluna "Perdido")                      | ✅     |
| 4.2g | Banner de alerta para leads urgentes (> 3h sem resposta)                   | ✅     |

---

### 4.3 Filtros

| #   | Tarefa                                                        | Status |
|-----|---------------------------------------------------------------|--------|
| 4.3a | Filtro por período: hoje / 7 dias / 30 dias                 | ✅     |
| 4.3b | Filtro por canal de origem                                   | ✅     |

---

### 4.4 Gráficos

| #   | Tarefa                                                      | Status |
|-----|-------------------------------------------------------------|--------|
| 4.4a | Instalar biblioteca de gráficos (`recharts`)               | ✅     |
| 4.4b | Gráfico de barras: leads por canal ao longo do tempo       | ✅     |
| 4.4c | Gráfico de funil: quantos leads em cada etapa              | ✅     |

---

**Critério de conclusão do M4:** ✅ Dona da loja acessa o dashboard e consegue responder: quantos leads chegaram, por qual canal, quanto tempo estão esperando e qual a taxa de conversão. Filtros de período e canal funcionando. Gráficos com recharts. Dados mockados, layout final.

**Concluído em:** 2026-04-20 | Branch: `feature/dashboard-gerencial`

---

---

## MILESTONE 5 — Auth + Banco de Dados (Supabase)

> **Objetivo:** Conectar a aplicação ao Supabase — autenticação real, banco de dados estruturado e RLS por perfil.
>
> **Entrega:** Login funciona com os 3 perfis. Dados vêm do Supabase. Mocks são substituídos por queries reais.

---

### 5.1 Setup do Supabase

| #   | Tarefa                                                            | Status |
|-----|-------------------------------------------------------------------|--------|
| 5.1a | Criar projeto no Supabase                                       | ✅     |
| 5.1b | Configurar variáveis de ambiente em `.env.local`                 | ✅     |
| 5.1c | Configurar Supabase Client (browser) e Server (SSR)             | ✅     |

---

### 5.2 Banco de Dados — Migrations

| #   | Tarefa                                                                         | Status |
|-----|--------------------------------------------------------------------------------|--------|
| 5.2a | Criar tabela `users` (id, email, name, role, created_at)                      | ✅     |
| 5.2b | Criar tabela `leads` (id, name, channel, status, funnel_stage, created_at, last_message_at) | ✅ |
| 5.2c | Criar tabela `lead_notes` (id, lead_id, user_id, content, value_range, created_at) | ✅ |
| 5.2d | Criar tabela `lead_history` (id, lead_id, user_id, from_stage, to_stage, changed_at) | ✅ |
| 5.2e | Criar tabela `followups` (id, lead_id, user_id, scheduled_at, notes, done)   | ✅     |
| 5.2f | Criar índices nas colunas mais consultadas                                    | ⬜     |

---

### 5.3 Row Level Security (RLS)

| #   | Tarefa                                                                  | Status |
|-----|-------------------------------------------------------------------------|--------|
| 5.3a | Ativar RLS em todas as tabelas                                         | ✅     |
| 5.3b | Política: `agency` → acesso total (CRUD em tudo)                       | ✅     |
| 5.3c | Política: `owner` → leitura de leads, notas, histórico, dashboard     | ✅     |
| 5.3d | Política: `seller` → CRUD em leads/notas/followups, sem dashboard     | ✅     |
| 5.3e | Testar RLS: seller não acessa dashboard, owner não move cards          | ⬜     |

**Matriz de permissões (referência do PRD):**

| Funcionalidade               | Agência | Dona da Loja | Vendedora |
|------------------------------|---------|--------------|-----------|
| Visualizar Kanban completo   | ✅      | ✅           | ✅        |
| Mover cards no funil         | ✅      | ❌           | ✅        |
| Registrar observações        | ✅      | ❌           | ✅        |
| Agendar follow-ups           | ✅      | ❌           | ✅        |
| Visualizar dashboard         | ✅      | ✅           | ❌        |
| Gerenciar usuários           | ✅      | ❌           | ❌        |
| Configurar integrações       | ✅      | ❌           | ❌        |
| Exportar relatórios          | ✅      | ✅           | ❌        |

---

### 5.4 Autenticação

| #   | Tarefa                                                               | Status |
|-----|----------------------------------------------------------------------|--------|
| 5.4a | Configurar Supabase Auth (email + senha)                            | ✅     |
| 5.4b | Criar página de login (`/auth/login`)                               | ✅     |
| 5.4c | Criar middleware Next.js para proteger rotas autenticadas           | ✅     |
| 5.4d | Lógica de redirecionamento por perfil após login                    | ✅     |
| 5.4e | Página de logout                                                    | ✅     |
| 5.4f | Testar login com os 3 perfis                                        | ✅     |

---

### 5.5 Substituir Mocks por Dados Reais

| #   | Tarefa                                                                    | Status |
|-----|---------------------------------------------------------------------------|--------|
| 5.5a | Criar Server Actions para buscar leads agrupados por `funnel_stage`      | ✅     |
| 5.5b | Criar Server Actions para atualizar `funnel_stage` (drag-and-drop)       | ✅     |
| 5.5c | Criar Server Actions para salvar/buscar observações (`lead_notes`)       | ✅     |
| 5.5d | Criar Server Actions para salvar/buscar follow-ups                       | ✅     |
| 5.5e | Criar Server Actions para registrar histórico (`lead_history`)           | ✅     |
| 5.5f | Criar Server Actions para indicadores do dashboard                       | ⬜     |
| 5.5g | Gerar tipos TypeScript do Supabase (`types/supabase.ts`)                 | ✅     |
| 5.5h | Criar seed de dados para testar com dados reais                          | ⬜     |

---

### 5.6 Supabase Realtime

| #   | Tarefa                                                                  | Status |
|-----|-------------------------------------------------------------------------|--------|
| 5.6a | Configurar Supabase Realtime para a tabela `leads`                     | ⬜     |
| 5.6b | Kanban atualiza em tempo real para todos os usuários logados           | ⬜     |
| 5.6c | Movimentação de card por uma vendedora reflete para os outros perfis   | ⬜     |

---

**Critério de conclusão do M5:**
Login funciona com os 3 perfis. Cada perfil é redirecionado para a tela correta. Todos os dados vêm do Supabase. RLS ativo e testado. Realtime funcionando no Kanban.

**Em andamento desde:** 2026-06-05 | Branch: `feature/supabase-auth-banco` → mergeada em `master`

**O que foi concluído (sessão 1 — 2026-06-05):**
- Setup completo do Supabase (projeto, env vars, client browser + server SSR)
- Todas as 5 tabelas criadas com migrations
- RLS ativo em todas as tabelas com `get_my_role()` (SECURITY DEFINER — sem recursão)
- Auth completo: login, logout, middleware, redirect por role, proteção de rotas
- 3 usuários cadastrados e testados (agency, owner, seller)
- Tipos TypeScript gerados (`types/supabase.ts`)

**O que foi concluído (sessão 2 — 2026-06-05):**
- 2 migrations aplicadas: enums `entrada`, `atendido`, `veio_a_loja` alinhados com o código; colunas `assigned_to` e `stage_entered_at` adicionadas à tabela `leads`
- `lib/actions/leads.ts` — `fetchLeads`, `fetchLeadHistory`, `createLead`, `moveLeadStage`, `updateLeadValueRange`, `deleteLead` (com verificação de role no servidor)
- `lib/actions/notes.ts` — `fetchNotes`, `createNote`
- `lib/actions/followups.ts` — `fetchFollowups`, `createFollowup`, `toggleFollowupDone`
- `KanbanContext` migrado: mock data substituído por Server Actions com optimistic updates e rollback automático
- `KanbanBoard` atualizado com loading state
- Toda action protegida com `requireAuth()` — `supabase.auth.getUser()` no servidor
- PR #5 mergeado em `master`

**Pendente para concluir M5:**
- 5.2f: Índices nas colunas mais consultadas
- 5.3e: Teste formal de RLS (seller sem dashboard, owner sem mover cards)
- 5.5f: Server Actions para indicadores do dashboard (dados reais)
- 5.5h: Seed de dados para testar com dados reais
- 5.6a–5.6c: Supabase Realtime no Kanban

---

---

## MILESTONE 6 — Automações

> **Objetivo:** O sistema age de forma proativa, sem depender de ação manual da vendedora.
>
> **Entrega:** Leads se movem automaticamente, cards mudam de cor e notificações aparecem nos momentos certos.

---

### 6.1 Movimentação Automática para Follow-up

| #   | Tarefa                                                                         | Status |
|-----|--------------------------------------------------------------------------------|--------|
| 6.1a | Criar cron job (Supabase Edge Function ou Vercel) que roda a cada hora        | ⬜     |
| 6.1b | Leads em "Lead Atendido" há mais de 24h → mover para "Follow-up 1"           | ⬜     |
| 6.1c | Leads em "Follow-up 1" há mais de 24h → mover para "Follow-up 2"             | ⬜     |
| 6.1d | Leads em "Follow-up 2" há mais de 24h → mover para "Follow-up 3"             | ⬜     |
| 6.1e | Registrar movimentação em `lead_history` com `user_id = system`               | ⬜     |

---

### 6.2 Notificações no Sistema

| #   | Tarefa                                                               | Status |
|-----|----------------------------------------------------------------------|--------|
| 6.2a | Criar componente de notificações (sino no header)                   | ⬜     |
| 6.2b | Notificação: lead sem resposta há mais de 3h                        | ⬜     |
| 6.2c | Notificação: lead movido automaticamente pelo sistema               | ⬜     |
| 6.2d | Notificação: follow-up agendado a menos de 1h                       | ⬜     |
| 6.2e | Marcar notificação como lida                                        | ⬜     |

---

**Critério de conclusão do M6:**
Leads se movem automaticamente sem intervenção manual. Notificações aparecem nos momentos corretos. Cards vermelhos pulsam conforme o tempo passa (já implementado no M2, validar com dados reais).

---

---

## MILESTONE 7 — Integrações (WhatsApp / Instagram / Messenger)

> **Objetivo:** Leads chegam automaticamente ao CRM a partir das mensagens recebidas nos canais.
>
> **Entrega:** Cliente manda mensagem no WhatsApp → card criado automaticamente no Kanban.

---

### 7.1 WhatsApp — Evolution API

| #   | Tarefa                                                                         | Status |
|-----|--------------------------------------------------------------------------------|--------|
| 7.1a | Configurar instância na Evolution API                                         | ⬜     |
| 7.1b | Criar Route Handler (`/api/webhooks/whatsapp`) para receber eventos           | ⬜     |
| 7.1c | Primeira mensagem de número novo → criar lead com `channel = whatsapp`        | ⬜     |
| 7.1d | Lead criado na coluna "Entrada do Lead" automaticamente                       | ⬜     |
| 7.1e | Ignorar mensagens duplicadas (número já tem lead ativo)                       | ⬜     |
| 7.1f | Testar fluxo ponta a ponta com número real                                    | ⬜     |

---

### 7.2 Instagram Direct e Messenger — Meta Graph API

| #   | Tarefa                                                                               | Status |
|-----|--------------------------------------------------------------------------------------|--------|
| 7.2a | Configurar aplicativo no Meta for Developers                                        | ⬜     |
| 7.2b | Obter permissões: `instagram_manage_messages`, `pages_messaging`                    | ⬜     |
| 7.2c | Criar Route Handler (`/api/webhooks/meta`) para receber eventos                     | ⬜     |
| 7.2d | Primeira mensagem no Instagram Direct → criar lead com `channel = instagram`        | ⬜     |
| 7.2e | Primeira mensagem no Messenger → criar lead com `channel = messenger`               | ⬜     |
| 7.2f | Verificação do webhook Meta (endpoint GET)                                          | ⬜     |
| 7.2g | Testar com conta real do Instagram e página do Facebook                              | ⬜     |

---

### 7.3 Configurações de Integração (Painel Admin)

| #   | Tarefa                                                           | Status |
|-----|------------------------------------------------------------------|--------|
| 7.3a | Criar página `/settings/integrations` (acesso: agency)          | ⬜     |
| 7.3b | Exibir status de cada integração (ativa / inativa)              | ⬜     |
| 7.3c | Campo para configurar token / URL da Evolution API              | ⬜     |
| 7.3d | Salvar tokens de forma segura nas variáveis de ambiente         | ⬜     |

---

**Critério de conclusão do M7:**
Mensagem no WhatsApp da loja gera card no Kanban automaticamente. Mesmo fluxo funciona para Instagram Direct e Messenger.

---

---

## MILESTONE 8 — Polimento e Deploy Final

> **Objetivo:** Sistema estável, responsivo e pronto para uso real pela equipe da Ellen Calçados.
>
> **Entrega:** Plataforma em produção na Vercel, com os 3 usuários configurados e treinados.

---

### 8.1 Responsividade Mobile

| #   | Tarefa                                                            | Status |
|-----|-------------------------------------------------------------------|--------|
| 8.1a | Testar todas as telas no mobile (foco na vendedora)              | ⬜     |
| 8.1b | Kanban com scroll horizontal no mobile                           | ⬜     |
| 8.1c | Painel lateral abre em tela cheia no mobile                      | ⬜     |
| 8.1d | Calendário funcional no mobile                                   | ⬜     |

---

### 8.2 Testes e Estabilidade

| #   | Tarefa                                                                   | Status |
|-----|--------------------------------------------------------------------------|--------|
| 8.2a | Testar todos os fluxos com os 3 perfis de usuário                       | ⬜     |
| 8.2b | Testar RLS: seller sem acesso ao dashboard, owner sem mover cards       | ⬜     |
| 8.2c | Testar automações: lead move para follow-up após 24h                    | ⬜     |
| 8.2d | Testar alertas: card fica vermelho após 3h                              | ⬜     |
| 8.2e | Testar integrações com mensagens reais                                  | ⬜     |

---

### 8.3 Performance

| #   | Tarefa                                                                    | Status |
|-----|---------------------------------------------------------------------------|--------|
| 8.3a | Kanban carrega em menos de 2s com 200 leads ativos                       | ⬜     |
| 8.3b | Loading states e skeletons nas telas principais                          | ⬜     |
| 8.3c | Otimizar queries com índices no Supabase                                 | ⬜     |

---

### 8.4 Deploy e Configuração de Produção

| #   | Tarefa                                                              | Status |
|-----|---------------------------------------------------------------------|--------|
| 8.4a | Deploy na Vercel com variáveis de ambiente de produção             | ⬜     |
| 8.4b | Ativar domínio customizado (se houver)                             | ⬜     |
| 8.4c | Configurar webhooks apontando para URL de produção                 | ⬜     |
| 8.4d | Criar os 3 usuários reais no Supabase:                            | ⬜     |
|      | — Agência: DC Mídias                                               |        |
|      | — Dona da Loja: Ellen                                               |        |
|      | — Vendedora: Giseli                                                 |        |

---

### 8.5 Documentação de Uso

| #   | Tarefa                                                                          | Status |
|-----|---------------------------------------------------------------------------------|--------|
| 8.5a | Guia rápido para a vendedora (mover leads, observações, follow-ups)            | ⬜     |
| 8.5b | Guia para a dona da loja (ler dashboard, interpretar indicadores)              | ⬜     |
| 8.5c | Instruções de manutenção para a agência                                        | ⬜     |

---

**Critério de conclusão do M8:**
Sistema em produção na Vercel. Funcionando com dados reais. Todos os usuários com acesso configurado. Responsivo no celular da vendedora. Documentação entregue.

---

---

## RESUMO GERAL

| #  | Milestone                        | Foco                              | Status |
|----|----------------------------------|-----------------------------------|--------|
| M1 | Fundação: Projeto + Layout       | Setup, tipos, mocks, UI base     | ✅     |
| M2 | Kanban Core                      | Colunas, cards, drag-drop, cores | ✅     |
| M3 | Operação da Vendedora            | Observações, follow-ups, agenda  | ✅     |
| M4 | Dashboard Gerencial              | Métricas, gráficos, filtros      | ✅     |
| M5 | Auth + Banco (Supabase)          | Login, migrations, RLS, Realtime | ⬜     |
| M6 | Automações                       | Cron jobs, notificações          | ⬜     |
| M7 | Integrações                      | WhatsApp, Instagram, Messenger   | ⬜     |
| M8 | Polimento e Deploy               | Mobile, testes, produção         | ⬜     |

---

> Atualizar os status conforme cada tarefa for concluída.
> Usar ⬜ → 🔄 → ✅ para rastrear o progresso.

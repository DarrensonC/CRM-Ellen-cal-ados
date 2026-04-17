# CLAUDE.md — CRM DC Mídias: Loja Ellen Calçados

## CONTEXTO DO PROJETO

CRM web para a Loja Ellen Calçados, desenvolvido pela DC Mídias.

O problema central: leads chegam pelo WhatsApp, Instagram e Messenger e ficam sem resposta por horas ou dias. Não há visibilidade para a gestão sobre tempo de resposta, etapa do funil ou follow-ups pendentes.

A solução: plataforma web com Kanban visual, multi-usuário, dashboard gerencial e integrações com os 3 canais de origem dos leads.

---

## STACK TÉCNICA

- **Framework:** Next.js (App Router)
- **UI:** React + Tailwind CSS
- **Banco de dados:** Supabase (PostgreSQL)
- **Auth:** Supabase Auth
- **Realtime:** Supabase Realtime
- **Hospedagem:** Vercel
- **Integrações:** Evolution API (WhatsApp) + Meta Graph API (Instagram/Messenger)

---

## PERFIS DE USUÁRIO

| Perfil        | Nível         | O que pode fazer                                              |
|---------------|---------------|---------------------------------------------------------------|
| Agência       | Admin total   | Tudo: configurar, criar usuários, gerenciar integrações      |
| Dona da Loja  | Gerencial     | Ver Kanban, dashboard, relatórios — não opera o funil        |
| Vendedora     | Operacional   | Mover cards, registrar observações, agendar follow-ups       |

---

## FUNIL (COLUNAS DO KANBAN)

1. Entrada do Lead
2. Lead Atendido
3. Follow-up 1
4. Follow-up 2
5. Follow-up 3
6. Perdido
7. Fechado
8. Veio à Loja

---

## REGRAS DE NEGÓCIO CRÍTICAS

- Lead sem resposta há **mais de 3h** → card pulsa em vermelho
- Lead sem retorno do cliente após **24h** → movido automaticamente para Follow-up 1
- Cada lead deve registrar: canal de origem, horário de entrada, observações da vendedora (o que busca + faixa de valor)
- Movimentações no funil devem ser registradas com timestamp para auditoria

---

## CONVENÇÕES DE CÓDIGO

- Usar **TypeScript** em todos os arquivos
- Componentes em `PascalCase`
- Funções utilitárias em `camelCase`
- Variáveis de ambiente em `.env.local` — nunca hardcoded
- Usar **Server Components** por padrão; `"use client"` apenas quando necessário
- Queries ao Supabase feitas via Server Actions ou Route Handlers — nunca direto no cliente
- Row Level Security (RLS) ativo no Supabase para todos os perfis

---

## ESTRUTURA DE PASTAS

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

/types
  index.ts           → tipos globais do domínio

/supabase
  /migrations        → migrations SQL versionadas
```

---

## BANCO DE DADOS — TABELAS PRINCIPAIS

```sql
users          -- perfis de usuário com role (agency | owner | seller)
leads          -- leads com canal, status, timestamps
lead_notes     -- observações registradas pela vendedora
lead_history   -- log de movimentações no funil (auditoria)
followups      -- agendamentos de follow-up com data/hora
```

---

## DESIGN

Referências visuais:
- **Kommo CRM** — pipeline Kanban por canal, cards com histórico
- **monday.com** — cores por status: verde / amarelo / vermelho pulsante
- **Linear** — tipografia limpa, hierarquia visual, sem poluição

Cores de status dos cards:
- `verde` → lead em dia
- `amarelo` → aguardando há mais de 1h
- `vermelho pulsante` → sem resposta há mais de 3h (animação CSS)

---

## MILESTONES

1. Fundação — Auth + estrutura de banco
2. Kanban Core — colunas, cards, drag-and-drop, alerta visual
3. Operação da Vendedora — observações, faixa de valor, follow-ups, histórico
4. Dashboard Gerencial — indicadores em tempo real
5. Automações — movimentação automática, notificações, lembretes
6. Integrações — WhatsApp, Instagram, Messenger (webhooks)
7. Polimento e deploy final

---

## COMANDOS

```bash
# Instalar dependências
npm install

# Rodar em desenvolvimento
npm run dev

# Gerar tipos TypeScript do Supabase
npx supabase gen types typescript --project-id YOUR_PROJECT_ID > types/supabase.ts

# Build de produção
npm run build
```

---

## OBSERVAÇÕES IMPORTANTES

- Comunicar sempre em **português** com o usuário
- Antes de criar arquivos novos, verificar se já existe algo equivalente
- Não adicionar dependências sem justificar ao usuário
- Priorizar a entrega por milestone — não pular etapas
- Testar RLS no Supabase antes de considerar qualquer milestone completo
- O sistema precisa funcionar em mobile para a vendedora usar no celular

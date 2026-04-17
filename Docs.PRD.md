<img src="dc-midias-logo.svg" alt="DC Mídias" width="200"/>

# PRD — CRM DC Mídias: Loja Ellen Calçados

**Versão:** 1.0
**Data:** 2026-04-17
**Responsável:** DC Mídias (darrenson@dcmidias.com.br)
**Cliente:** Loja Ellen Calçados

---

## 1. PROBLEMA

A Loja Ellen Calçados investe em anúncios pagos, mas a conversão está abaixo do esperado por um problema interno: o atendimento é lento e sem padrão.

- Leads chegam pelo WhatsApp, Instagram e Messenger
- Ficam horas — às vezes dias — sem resposta
- Quando atendidos, o contato é feito sem contexto, sem histórico e sem follow-up estruturado
- A gestão não tem visibilidade: não sabe quantos leads estão parados, quanto tempo esperou cada um, nem se a vendedora está atendendo bem

O problema não é falta de demanda — é falta de controle e responsabilidade no processo de atendimento.

---

## 2. SOLUÇÃO

Plataforma web CRM com:

- Login por perfil (Agência, Dona da Loja, Vendedora)
- Painel Kanban visual centralizando todos os leads dos 3 canais
- Contador de tempo em espera por lead
- Alerta visual (card pulsando em vermelho) para leads sem resposta há mais de 3h
- Movimentação automática para Follow-up após 24h sem retorno do cliente
- Dashboard gerencial com indicadores em tempo real
- Calendário de follow-ups integrado ao card do lead

---

## 3. PERSONAS

### Agência — DC Mídias (Admin)
- Acesso total ao sistema
- Configura o funil, gerencia integrações, cria e edita usuários
- Visualiza todos os dados de todos os clientes
- Perfil técnico: responsável pela manutenção e evolução do CRM

### Dona da Loja — Ellen
- Acesso gerencial
- Visualiza o Kanban completo
- Acompanha o dashboard com indicadores de atendimento
- Monitora tempo de resposta da vendedora e leads parados
- Não opera o funil — supervisiona e toma decisões com base nos dados

### Vendedora
- Acesso operacional
- Recebe os leads no Kanban
- Move os cards pelo funil
- Registra observações no lead (o que busca + faixa de valor)
- Agenda follow-ups no calendário
- Atualiza status de cada lead
- Usa o sistema no dia a dia do atendimento

---

## 4. FUNIL DE ATENDIMENTO

O funil é estruturado em 8 etapas (colunas do Kanban):

| # | Etapa          | Descrição                                                     |
|---|----------------|---------------------------------------------------------------|
| 1 | Entrada do Lead | Lead acabou de chegar — ainda não foi atendido               |
| 2 | Lead Atendido  | Vendedora respondeu pela primeira vez                         |
| 3 | Follow-up 1    | Cliente não retornou em 24h após o atendimento inicial        |
| 4 | Follow-up 2    | Segunda tentativa de recontato                                |
| 5 | Follow-up 3    | Terceira tentativa de recontato                               |
| 6 | Perdido        | Lead não respondeu após 3 follow-ups ou desistiu              |
| 7 | Fechado        | Venda realizada                                               |
| 8 | Veio à Loja    | Cliente compareceu fisicamente à loja                         |

---

## 5. REQUISITOS FUNCIONAIS

### 5.1 Kanban

- Painel visual com as 8 colunas do funil
- Cada card exibe:
  - Nome do lead
  - Canal de origem (WhatsApp, Instagram ou Messenger) com ícone
  - Horário da primeira mensagem
  - Contador de tempo em espera (tempo decorrido desde a última mensagem)
  - Observações da vendedora (o que busca + faixa de valor)
- Cards com mais de 3h sem resposta pulsam em vermelho
- Leads sem retorno após 24h são movidos automaticamente para Follow-up 1
- Drag-and-drop para movimentação manual entre colunas
- Clique no card abre o painel de detalhes do lead

### 5.2 Card de Lead — Painel de Detalhes

Ao clicar num card, abre um painel lateral com:
- Histórico completo de observações da vendedora
- Campo para adicionar nova observação
- Botão para agendar follow-up
- Campo de faixa de valor de interesse
- Canal de origem + data/hora de entrada
- Histórico de movimentações no funil (com timestamp)

### 5.3 Multi Usuário com Permissões

| Funcionalidade               | Agência | Dona da Loja | Vendedora |
|-----------------------------|---------|--------------|-----------|
| Visualizar Kanban completo  | ✅      | ✅           | ✅        |
| Mover cards no funil        | ✅      | ❌           | ✅        |
| Registrar observações       | ✅      | ❌           | ✅        |
| Agendar follow-ups          | ✅      | ❌           | ✅        |
| Visualizar dashboard        | ✅      | ✅           | ❌        |
| Gerenciar usuários          | ✅      | ❌           | ❌        |
| Configurar integrações      | ✅      | ❌           | ❌        |
| Exportar relatórios         | ✅      | ✅           | ❌        |

### 5.4 Dashboard

Indicadores em tempo real para Agência e Dona da Loja:

- Total de leads por canal (WhatsApp / Instagram / Messenger)
- Tempo médio de primeira resposta (em horas)
- Leads parados por etapa do funil
- Taxa de conversão (Fechado / Total de leads)
- Leads que vieram à loja
- Leads perdidos no período
- Comparativo semanal/mensal

### 5.5 Integrações (API)

Recebimento automático de leads:

- **WhatsApp:** via Evolution API
- **Instagram Direct:** via Meta Graph API
- **Messenger:** via Meta Graph API

Fluxo: quando o cliente envia a primeira mensagem em qualquer canal, um card é criado automaticamente na coluna "Entrada do Lead" com o canal de origem identificado.

### 5.6 Calendário

- Agendamento de follow-ups com data e hora
- A vendedora agenda o próximo contato diretamente no card do lead
- Visualização em formato de calendário (mensal/semanal)
- Notificação/lembrete no sistema quando o follow-up estiver próximo
- Follow-up agendado fica visível no card do Kanban

### 5.7 Notificações

- Alerta no sistema quando um lead fica mais de 3h sem resposta
- Lembrete quando um follow-up agendado está próximo
- Notificação quando um lead é movido automaticamente pelo sistema

---

## 6. REQUISITOS NÃO FUNCIONAIS

- **Autenticação:** Login seguro por email + senha com JWT
- **Responsividade:** Interface funcional em desktop e mobile (para a vendedora usar no celular)
- **Performance:** Kanban carrega em menos de 2s com até 200 leads ativos
- **Tempo real:** Atualizações no Kanban refletem imediatamente para todos os usuários logados (Supabase Realtime)
- **Segurança:** Row Level Security (RLS) no Supabase para isolamento de dados por perfil

---

## 7. REFERÊNCIAS DE DESIGN

| Referência    | O que inspira                                                              |
|---------------|----------------------------------------------------------------------------|
| Kommo CRM     | Pipeline Kanban por canal de origem, histórico integrado, foco em chat    |
| monday.com    | Sistema de cores por status (verde/amarelo/vermelho), alertas visuais     |
| Linear        | Tipografia limpa, hierarquia visual, dados densos apresentados de forma leve |

**Paleta de cores para status:**
- Verde: Lead atendido / em dia
- Amarelo: Atenção — lead aguardando há mais de 1h
- Vermelho pulsante: Urgente — lead sem resposta há mais de 3h

---

## 8. STACK TÉCNICA

| Camada       | Tecnologia                        |
|--------------|-----------------------------------|
| Frontend     | Next.js + React (App Router)      |
| Hospedagem   | Vercel                            |
| Banco de dados | Supabase (PostgreSQL)           |
| Realtime     | Supabase Realtime                 |
| Auth         | Supabase Auth                     |
| Integrações  | Evolution API / Meta Graph API |
| IA           | Claude Code (desenvolvimento)     |

---

## 9. MILESTONES DE DESENVOLVIMENTO

### Milestone 1 — Fundação (Auth + Estrutura)
- Setup Next.js + Supabase
- Sistema de autenticação com 3 perfis
- Estrutura de banco de dados (leads, usuários, funil, observações)
- Layout base com sidebar e navegação por perfil

**Entrega:** Login funcional com redirecionamento por perfil

---

### Milestone 2 — Kanban Core
- Painel Kanban com as 8 colunas
- Cards de lead com canal de origem, horário e contador de tempo
- Drag-and-drop entre colunas
- Indicador visual (vermelho pulsante) para leads sem resposta há mais de 3h
- Painel lateral de detalhes do card

**Entrega:** Vendedora consegue ver e mover leads no funil

---

### Milestone 3 — Operação da Vendedora
- Registro de observações no lead
- Campo de faixa de valor
- Agendamento de follow-ups com calendário
- Histórico de movimentações do lead

**Entrega:** Vendedora consegue operar o funil completo

---

### Milestone 4 — Dashboard Gerencial
- Indicadores em tempo real
- Total de leads por canal
- Tempo médio de resposta
- Taxa de conversão
- Leads parados por etapa

**Entrega:** Dona da loja consegue acompanhar o desempenho em tempo real

---

### Milestone 5 — Automações
- Movimentação automática para Follow-up 1 após 24h sem retorno
- Notificações para leads em espera há mais de 3h
- Lembretes de follow-ups agendados

**Entrega:** Sistema funciona de forma proativa, sem depender de ação manual

---

### Milestone 6 — Integrações
- Integração com WhatsApp via Z-API ou Evolution API
- Integração com Instagram Direct e Messenger via Meta Graph API
- Webhook para criação automática de cards ao receber primeira mensagem

**Entrega:** Leads chegam automaticamente ao CRM pelo canal de origem

---

### Milestone 7 — Polimento e Entrega
- Refinamento de UI/UX
- Testes de carga e edge cases
- Documentação de uso para cada perfil
- Deploy final em produção na Vercel

**Entrega:** Sistema pronto para uso pela Ellen Calçados

---

## 10. CRITÉRIOS DE SUCESSO

- Tempo médio de primeira resposta reduz para menos de 1h
- 100% dos leads ficam registrados e rastreáveis no CRM
- Dona da loja consegue identificar leads parados sem perguntar para a vendedora
- Taxa de conversão aumenta em relação ao período sem CRM
- Zero leads "perdidos" por esquecimento — todos têm follow-up registrado

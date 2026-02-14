# Product Requirements Document (PRD)

## CRM APEX - Sistema de CRM de Vendas

**Versão:** 1.0
**Data:** 2026-02-12
**Autor:** Morgan (@pm)
**Status:** Draft - Aguardando Aprovação

---

## Changelog

| Date       | Version | Description          | Author       |
| ---------- | ------- | -------------------- | ------------ |
| 2026-02-12 | 1.0     | Initial PRD creation | Morgan (@pm) |

---

## 1. Goals and Background Context

### Goals

- **Habilitar equipe de vendas** (1-5 usuários) a gerenciar leads e oportunidades de forma estruturada e centralizada
- **Automatizar follow-ups** e tarefas repetitivas para aumentar produtividade da equipe de vendas
- **Fornecer visibilidade** do pipeline de vendas através de dashboards e relatórios em tempo real
- **Integrar comunicação** (email + WhatsApp) no contexto do CRM para centralizar todas as interações com clientes
- **Entregar MVP em 12 semanas** com funcionalidades core funcionais e infraestrutura escalável

### Background

O **CRM APEX** é um sistema CRM customizado desenvolvido especificamente para pequenas equipes de vendas (1-5 usuários) que operam com ciclo de vendas moderado (semanas). O projeto visa resolver a fragmentação de informações de clientes espalhadas entre emails, planilhas e WhatsApp, centralizando todas as interações em uma única plataforma.

**Contexto do Negócio:**

- **Tamanho da equipe:** Pequena (1-5 usuários concorrentes)
- **Ciclo de vendas:** Moderado (semanas) - múltiplas interações, propostas comerciais, negociação
- **Dor principal:** Falta de visibilidade do pipeline, follow-ups manuais esquecidos, comunicação descentralizada
- **Oportunidade:** Aumentar taxa de conversão através de automação inteligente e visibilidade de métricas

**Tech Stack Escolhido:**

- **Frontend:** Next.js 16+ (App Router), React 18+, TypeScript, Tailwind CSS
- **Backend:** tRPC (type-safe APIs), Supabase PostgreSQL
- **State Management:** Zustand (global), React Query (server state)
- **Autenticação:** Supabase Auth (email/password + Google SSO)
- **Deploy:** Vercel (frontend) + Supabase (database, auth, storage)
- **Integrações:** Gmail API, WhatsApp Business API (Twilio)

---

## 2. Functional Requirements

### FR-1: Gestão de Leads/Clientes

**Objetivo:** Centralizar informações de leads e clientes com histórico completo de interações.

- **FR-1.1:** CRUD completo de Leads (criar, visualizar, editar, deletar)
- **FR-1.2:** CRUD completo de Clientes (conversão de Lead → Cliente)
- **FR-1.3:** Histórico de interações (timeline de atividades: calls, emails, reuniões, notas)
- **FR-1.4:** Campos customizáveis:
  - Básicos: nome*, empresa, telefone, email*, fonte, status
  - Assignação: responsável (assigned_to)
  - Metadata: created_at, updated_at, created_by
- **FR-1.5:** Busca e filtros avançados:
  - Por status (New, Contacted, Qualified, Lost, Converted)
  - Por fonte (Website, Referral, Cold Call, Social Media)
  - Por responsável
  - Por data de criação

---

### FR-2: Pipeline de Vendas

**Objetivo:** Visualizar e gerenciar oportunidades de venda através de pipeline Kanban.

- **FR-2.1:** Visualização Kanban do pipeline com colunas por stage
- **FR-2.2:** Stages de vendas customizáveis:
  - Padrão: Prospecção → Qualificação → Proposta → Negociação → Fechamento
  - Possibilidade de criar/editar/reordenar stages (Admin only)
- **FR-2.3:** Drag-and-drop para mover deals entre stages
- **FR-2.4:** Dados do Deal:
  - Título do deal\*
  - Lead associado\*
  - Valor estimado\*
  - Probabilidade de fechamento (0-100%)
  - Data esperada de fechamento
  - Responsável (assigned_to)
- **FR-2.5:** Forecast de vendas:
  - Cálculo: soma de (valor \* probabilidade) de deals abertos
  - Breakdown por stage
  - Comparação com meta mensal (se configurada)

---

### FR-3: Automação de Tarefas

**Objetivo:** Gerenciar tarefas de vendas e automatizar follow-ups.

- **FR-3.1:** Criação de tarefas com tipos:
  - Call, Email, Meeting, Follow-up, Other
- **FR-3.2:** Atribuição de tarefas:
  - Atribuir a usuário específico
  - Associar a lead ou deal
- **FR-3.3:** Lembretes automáticos:
  - Email notification 1 dia antes do due_date
  - Push notification no browser para tarefas do dia
  - Badge de contagem de tarefas atrasadas
- **FR-3.4:** Workflows automatizados (rules engine):
  - Exemplo: "Lead sem interação há 3 dias → Criar tarefa de follow-up"
  - Trigger: evento temporal ou mudança de status
  - Action: criar tarefa, enviar email, atualizar campo
- **FR-3.5:** Templates de tarefas recorrentes:
  - Salvar task template para reutilização rápida

---

### FR-4: Relatórios e Dashboards

**Objetivo:** Fornecer visibilidade de métricas de vendas.

- **FR-4.1:** Dashboard principal com KPIs:
  - Total de Leads (último mês)
  - Taxa de Conversão Lead → Cliente (%)
  - Valor Total do Pipeline
  - Deals Fechados no Mês
  - Forecast do Mês
  - Comparação com período anterior (growth %)
- **FR-4.2:** Relatório de performance individual:
  - Por vendedor: leads criados, deals abertos, deals fechados, valor total
  - Gráfico de barras comparativo
  - Ordenação por qualquer coluna
- **FR-4.3:** Funil de conversão:
  - Gráfico: Leads Criados → Qualificados → Em Negociação → Convertidos
  - Taxa de conversão entre cada etapa
  - Drill-down por etapa
- **FR-4.4:** Exportação de relatórios:
  - Formato CSV para tabelas
  - Formato PDF para dashboards
  - Nome de arquivo descritivo com data

---

### FR-5: Integração Email (Gmail/Outlook)

**Objetivo:** Sincronizar emails com leads/deals e habilitar envio a partir do CRM.

- **FR-5.1:** Sincronização bidirecional de emails:
  - Receber emails via Gmail API (OAuth2)
  - Enviar emails através do CRM usando conta conectada
  - Matching automático com leads (por email address)
- **FR-5.2:** Histórico de emails associado:
  - Exibir thread de emails na timeline do lead/deal
  - Indicador visual de enviado vs. recebido
  - Marcar como lido/não lido
- **FR-5.3:** Templates de email:
  - Criar e salvar templates reutilizáveis
  - Suporte a variáveis ({{nome_lead}}, {{empresa}})
  - Preview antes de enviar
- **FR-5.4:** Rastreamento de abertura (opcional MVP):
  - Pixel de tracking para saber se email foi aberto

---

### FR-6: Integração WhatsApp Business

**Objetivo:** Enviar e receber mensagens WhatsApp associadas a leads/deals.

- **FR-6.1:** Envio de mensagens WhatsApp:
  - A partir da página de detalhes do lead
  - Via Twilio WhatsApp Business API ou Meta API
- **FR-6.2:** Histórico de conversas:
  - Thread de mensagens estilo chat
  - Diferenciação visual enviado vs. recebido
  - Timestamps
  - Suporte a imagens/mídia (exibição inline)
- **FR-6.3:** Templates de mensagens rápidas:
  - Quick replies com variáveis
  - Salvar e reutilizar templates
- **FR-6.4:** Notificações de novas mensagens:
  - Push notification no browser
  - Badge de contagem de mensagens não lidas
  - Email notification opcional
  - Real-time update via Supabase Realtime

---

### FR-7: Autenticação e Controle de Acesso

**Objetivo:** Garantir acesso seguro e controlado ao sistema.

- **FR-7.1:** Login seguro:
  - Email + senha
  - Google SSO (single sign-on)
  - Sessão persistente via JWT com refresh automático
- **FR-7.2:** RBAC (Role-Based Access Control):
  - Roles: Admin, Manager, Vendedor
  - Permissões:
    - **Vendedor:** vê apenas leads/deals atribuídos a ele
    - **Manager:** vê todos os leads/deals da equipe
    - **Admin:** acesso total + configurações do sistema
- **FR-7.3:** Permissões granulares:
  - Criar/Editar/Deletar leads (baseado em ownership ou role)
  - Editar pipeline stages (Admin only)
  - Ver relatórios de outros vendedores (Manager/Admin only)
- **FR-7.4:** Auditoria de ações críticas:
  - Log de quem criou/editou/deletou leads
  - Campos `created_by`, `updated_by` em todas as tabelas principais

---

## 3. Non-Functional Requirements

### NFR-1: Performance

**Objetivo:** Garantir experiência de usuário fluida e responsiva.

- **NFR-1.1:** Tempo de resposta para operações CRUD: **< 1 segundo**
- **NFR-1.2:** Tempo de carregamento do dashboard: **< 2 segundos**
- **NFR-1.3:** Suporte a **5 usuários concorrentes** sem degradação de performance
- **NFR-1.4:** Caching agressivo:
  - React Query para cache de queries no client
  - Stale-while-revalidate para dados não críticos
  - Invalidação inteligente em mutations

---

### NFR-2: Segurança e Compliance

**Objetivo:** Proteger dados sensíveis e estar em conformidade com LGPD.

- **NFR-2.1:** LGPD Compliance:
  - Consentimento explícito para coleta de dados
  - Direito ao esquecimento (deletar dados de cliente)
  - Portabilidade de dados (exportação em formato legível)
  - Política de privacidade visível
- **NFR-2.2:** Criptografia de dados sensíveis:
  - HTTPS obrigatório em todas as comunicações
  - Dados em repouso protegidos via Supabase RLS (Row Level Security)
  - Tokens de integração (Gmail, WhatsApp) armazenados criptografados
- **NFR-2.3:** Auditoria de acesso:
  - Logs de visualização/edição de dados sensíveis
  - Rastreamento de quem acessou informações de clientes
- **NFR-2.4:** Controle de sessão:
  - Timeout de sessão após inatividade (30 minutos)
  - Logout em todos os dispositivos (opcional)

---

### NFR-3: Disponibilidade e Escalabilidade

**Objetivo:** Sistema confiável e preparado para crescimento.

- **NFR-3.1:** Uptime target: **99%** (SLA Vercel)
- **NFR-3.2:** Escalabilidade automática:
  - Vercel Edge Functions escalam automaticamente com tráfego
  - Supabase Connection Pooling para gerenciar conexões DB
- **NFR-3.3:** Backup automático:
  - Backup diário do banco de dados (Supabase)
  - Retenção de 7 dias
- **NFR-3.4:** Disaster recovery:
  - RPO (Recovery Point Objective): **< 24 horas**
  - RTO (Recovery Time Objective): **< 4 horas**

---

### NFR-4: Usabilidade

**Objetivo:** Interface intuitiva e acessível.

- **NFR-4.1:** Interface responsiva:
  - Desktop (1920x1080, 1366x768)
  - Tablet (768x1024)
  - Mobile (375x667, 414x896)
- **NFR-4.2:** Onboarding intuitivo:
  - Usuário deve conseguir criar primeiro lead em **< 15 minutos** após login
  - Tour guiado opcional em primeira utilização
- **NFR-4.3:** Atalhos de teclado para operações frequentes:
  - `Ctrl+N` → Novo lead
  - `Ctrl+K` → Search global
  - `Esc` → Fechar modal
- **NFR-4.4:** Feedback visual imediato:
  - Toast notifications para ações (success, error, info)
  - Loading states em todas as operações async
  - Validação inline em forms

---

### NFR-5: Manutenibilidade

**Objetivo:** Código fácil de manter e evoluir.

- **NFR-5.1:** TypeScript 100% tipado:
  - Zero `any` types em código de produção
  - Schemas Zod compartilhados entre frontend e backend (tRPC)
- **NFR-5.2:** Cobertura de testes:
  - Unit tests: **> 70%** de cobertura
  - E2E tests para fluxos críticos (login, criar lead, mover deal)
- **NFR-5.3:** Documentação:
  - README atualizado com instruções de setup
  - Documentação de APIs tRPC (via tRPC panel ou Swagger)
  - Comentários em código apenas onde lógica é complexa
- **NFR-5.4:** Design system consistente:
  - Componentes reutilizáveis em `/components/ui`
  - Tailwind config com cores, spacing, typography padronizados
  - Storybook para visualização de componentes (opcional MVP)

---

## 4. User Interface Design Goals

### Overall UX Vision

**Inspiração:** Pipedrive, HubSpot CRM - interface limpa, moderna, focada em produtividade.

**Princípios de Design:**

- **Clareza:** Informação hierarquizada, tipografia legível, espaçamento adequado
- **Eficiência:** Reduzir cliques necessários para ações frequentes (quick actions, modals)
- **Feedback:** Usuário sempre sabe o que está acontecendo (loading states, toast notifications)
- **Consistência:** Padrões visuais repetidos em toda aplicação

---

### Core Screens

#### 1. Dashboard (Página Inicial)

**Objetivo:** Visão geral de métricas e atividades recentes.

**Componentes:**

- **KPI Cards** (topo): Total Leads, Conversão %, Pipeline Value, Deals Fechados, Forecast
- **Gráficos:**
  - Funil de conversão (leads → clientes)
  - Forecast por mês (últimos 3 meses + previsão)
  - Performance por vendedor (gráfico de barras)
- **Atividades Recentes:** Timeline de últimas interações da equipe
- **Tarefas Pendentes:** Top 5 tarefas atrasadas ou do dia

---

#### 2. Leads List (Listagem de Leads)

**Objetivo:** Visualizar e filtrar leads rapidamente.

**Componentes:**

- **Tabela** com colunas: Nome, Empresa, Email, Telefone, Status, Fonte, Responsável, Data
- **Filtros** (sidebar): Status, Fonte, Responsável, Data de criação
- **Busca global:** Por nome, email ou empresa
- **Ações rápidas** (row actions):
  - Ver Detalhes (ícone de olho)
  - Editar (ícone de lápis)
  - Deletar (ícone de lixeira) - com confirmação
- **Botão "Novo Lead"** (floating action button ou header)
- **Paginação** (10/25/50 items per page)
- **Empty State:** Ilustração + CTA "Criar primeiro lead"

---

#### 3. Lead Detail (Detalhes do Lead)

**Objetivo:** Visualizar histórico completo de interações com o lead.

**Layout:**

- **Header:**
  - Nome do lead (editável inline)
  - Status badge (Novo, Contatado, Qualificado, Perdido, Convertido)
  - Botões de ação: Editar, Deletar, Converter para Cliente
- **Sidebar (esquerda - 30%):**
  - Informações básicas (empresa, email, telefone, fonte)
  - Responsável (assigned_to)
  - Datas (criado em, atualizado em)
  - Cards de ação rápida:
    - 📧 Enviar Email
    - 💬 Enviar WhatsApp
    - ✅ Criar Tarefa
    - 🔄 Converter para Cliente
- **Timeline (direita - 70%):**
  - Histórico de atividades (ordenado por data DESC):
    - Emails enviados/recebidos
    - Mensagens WhatsApp
    - Tarefas completadas
    - Notas manuais
    - Mudanças de status
  - Botão "Adicionar Nota" (bottom)

---

#### 4. Pipeline Kanban (Pipeline de Vendas)

**Objetivo:** Visualizar e mover deals entre stages.

**Layout:**

- **Header:**
  - Título: "Pipeline de Vendas"
  - Filtro: Ver todos / Meus deals
  - Total do pipeline (soma de valores de deals abertos)
- **Colunas Kanban:**
  - Uma coluna por stage (Prospecção, Qualificação, Proposta, Negociação, Fechamento)
  - Header de coluna: Nome do stage + Total de valor nesse stage
  - Cards de deal (drag-and-drop):
    - Título do deal
    - Lead associado
    - Valor estimado (formatado em BRL)
    - Probabilidade (%)
    - Responsável (avatar)
- **Drag-and-drop:**
  - Visual feedback durante drag (card com opacidade)
  - Drop zones destacadas
  - Animação suave ao mover
- **Botão "Novo Deal"** (floating action button)

---

#### 5. Tarefas (Listagem de Tarefas)

**Objetivo:** Gerenciar tarefas pendentes e atrasadas.

**Layout:**

- **Agrupamento por data:**
  - **Atrasadas** (badge vermelho com contagem)
  - **Hoje** (badge amarelo)
  - **Futuras** (agrupadas por semana)
- **Card de tarefa:**
  - Checkbox (marcar como completa inline)
  - Título da tarefa
  - Tipo (ícone: call, email, meeting, follow-up)
  - Lead/Deal associado (link)
  - Due date (com formatação relativa: "há 2 dias", "amanhã")
  - Prioridade (badge: Low, Medium, High, Urgent)
  - Responsável (avatar)
- **Filtros:**
  - Status (Pendente, Em Progresso, Completa)
  - Tipo de tarefa
  - Responsável
- **Botão "Nova Tarefa"**

---

#### 6. Relatórios (Reports)

**Objetivo:** Visualizar métricas detalhadas e exportar dados.

**Componentes:**

- **Filtro de período:** Última semana, Último mês, Último trimestre, Ano, Custom range
- **Tabs:**
  - **Visão Geral:** KPIs principais + funil de conversão
  - **Performance por Vendedor:** Tabela + gráfico de barras
  - **Pipeline por Stage:** Gráfico de barras horizontais + tabela de deals
  - **Atividades:** Gráfico de linha (atividades por dia)
- **Botão "Exportar":** CSV ou PDF (depende da tab ativa)

---

### Interaction Paradigms

**Modals:**

- Criação/Edição rápida (Lead, Deal, Tarefa, Template)
- Overlay escuro (backdrop)
- Fechar com Esc ou clique fora
- Animação de entrada/saída (fade + slide)

**Toast Notifications:**

- Posicionamento: Top-right
- Tipos: Success (verde), Error (vermelho), Info (azul), Warning (amarelo)
- Auto-dismiss após 5 segundos (ou manual com X)

**Infinite Scroll:**

- Para listas longas (leads, tarefas)
- Loading spinner ao atingir fim da página
- Fallback: paginação se infinite scroll falhar

**Real-time Updates:**

- Via Supabase Realtime
- Atualização automática de timeline quando novo email/WhatsApp chega
- Notificação toast: "Nova mensagem recebida de [Lead]"

---

### Accessibility Level

**Target:** WCAG 2.1 Level AA

**Requisitos:**

- **Navegação por teclado completa:**
  - Tab order lógico
  - Focus visible em todos os elementos interativos
  - Shortcuts documentados
- **Contraste de cores:** Mínimo 4.5:1 para texto normal, 3:1 para texto grande
- **Screen reader friendly:**
  - Aria labels em ícones e botões sem texto
  - Landmarks (nav, main, aside, footer)
  - Anúncios de mudanças dinâmicas (aria-live)
- **Formulários acessíveis:**
  - Labels visíveis para todos os inputs
  - Mensagens de erro associadas aos campos (aria-describedby)
  - Instruções claras

---

### Branding

**Logo:** CRM APEX (texto simples, sans-serif bold, cor primária)

**Paleta de Cores:**

- **Primary:** Blue (#3B82F6) - botões primários, links
- **Success:** Green (#10B981) - confirmações, status positivo
- **Warning:** Yellow (#F59E0B) - avisos, tarefas atrasadas
- **Error:** Red (#EF4444) - erros, ações destrutivas
- **Neutral:** Gray scale (#F3F4F6, #9CA3AF, #374151, #111827) - backgrounds, text

**Tipografia:**

- **Font Family:** Inter (Google Fonts)
- **Headings:** Bold, 24px-32px
- **Body:** Regular, 14px-16px
- **Small:** Regular, 12px-13px

**Tema Claro/Escuro:**

- Toggle no user menu (navbar)
- Persistir preferência no localStorage
- Auto-detect system preference na primeira utilização

---

### Target Platforms

**Prioridade 1 (MVP):**

- **Desktop:** Chrome, Firefox, Edge (últimas 2 versões)
- **Mobile Web:** Safari iOS, Chrome Android

**Prioridade 2 (pós-MVP):**

- Progressive Web App (PWA) - instalável
- Offline mode básico (cache de dados visualizados recentemente)

---

## 5. Technical Assumptions

### Repository Structure

**Tipo:** Monorepo (Next.js App Router)

**Estrutura de Pastas:**

```
crm-apex/
├── app/                    # Next.js App Router (SSR + Client Components)
│   ├── (auth)/            # Grupo de rotas autenticadas
│   │   ├── dashboard/
│   │   ├── leads/
│   │   ├── pipeline/
│   │   ├── tasks/
│   │   ├── reports/
│   │   └── settings/
│   ├── (public)/          # Grupo de rotas públicas
│   │   ├── login/
│   │   └── signup/
│   ├── api/               # API Routes (webhooks, external integrations)
│   └── layout.tsx         # Root layout
├── components/            # React components
│   ├── ui/                # Base components (Button, Input, Modal, etc.)
│   ├── features/          # Feature-specific components
│   └── layouts/           # Layout components (Sidebar, Navbar)
├── server/                # tRPC routers e business logic
│   ├── routers/           # tRPC routers (lead, deal, task, etc.)
│   ├── services/          # Business logic layer
│   └── db/                # Database client (Supabase)
├── lib/                   # Shared utilities
│   ├── schemas/           # Zod schemas (validação)
│   ├── utils/             # Helper functions
│   └── types/             # TypeScript types
├── integrations/          # External API wrappers
│   ├── gmail/             # Gmail API client
│   └── whatsapp/          # WhatsApp API client
├── public/                # Static assets
├── docs/                  # Documentação
│   ├── prd/               # Product Requirements
│   ├── architecture/      # Arquitetura técnica
│   └── stories/           # User stories
└── tests/                 # Tests (unit, integration, E2E)
    ├── unit/
    ├── integration/
    └── e2e/
```

---

### Service Architecture

**Tipo:** Monolith Modular

**Camadas:**

1. **Presentation Layer (app/):**
   - Next.js Server Components (SSR)
   - Client Components (interatividade)
   - tRPC client integration
2. **API Layer (server/routers/):**
   - tRPC routers (type-safe APIs)
   - Input validation (Zod schemas)
   - Permission checks (RBAC)
3. **Business Logic (server/services/):**
   - Domain logic isolado
   - Reutilizável entre routers
4. **Data Layer (server/db/):**
   - Supabase client
   - Row Level Security (RLS) policies
   - Database queries

**Vantagens do Monolith:**

- Simplicidade de deploy (single Vercel project)
- Shared types via tRPC
- Menor overhead de comunicação
- Ideal para equipe pequena (1-5 usuários)

---

### Database

**Provider:** Supabase PostgreSQL

**Schema Inicial:**

```sql
-- Users (gerenciado pelo Supabase Auth)
-- Extensão: tabela de user_roles

CREATE TABLE user_roles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('Admin', 'Manager', 'Vendedor')),
  created_at TIMESTAMP DEFAULT now(),
  UNIQUE(user_id)
);

-- Leads
CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  email TEXT,
  phone TEXT,
  company TEXT,
  status TEXT NOT NULL CHECK (status IN ('New', 'Contacted', 'Qualified', 'Lost', 'Converted')),
  source TEXT CHECK (source IN ('Website', 'Referral', 'Cold Call', 'Social Media')),
  assigned_to UUID REFERENCES auth.users(id),
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_leads_assigned_to ON leads(assigned_to);
CREATE INDEX idx_leads_created_at ON leads(created_at);

-- Pipeline Stages
CREATE TABLE pipeline_stages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  order INTEGER NOT NULL,
  color TEXT,
  is_active BOOLEAN DEFAULT true
);

-- Deals
CREATE TABLE deals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  lead_id UUID REFERENCES leads(id) ON DELETE SET NULL,
  stage_id UUID REFERENCES pipeline_stages(id),
  value DECIMAL(10, 2) NOT NULL,
  probability INTEGER CHECK (probability >= 0 AND probability <= 100),
  expected_close_date DATE,
  assigned_to UUID REFERENCES auth.users(id),
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

-- Tasks
CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  description TEXT,
  type TEXT NOT NULL CHECK (type IN ('Call', 'Email', 'Meeting', 'Follow-up', 'Other')),
  due_date TIMESTAMP NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('Pending', 'In Progress', 'Completed', 'Cancelled')),
  priority TEXT CHECK (priority IN ('Low', 'Medium', 'High', 'Urgent')),
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES deals(id) ON DELETE CASCADE,
  assigned_to UUID REFERENCES auth.users(id),
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMP DEFAULT now(),
  completed_at TIMESTAMP
);

-- Activities (Timeline)
CREATE TABLE activities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES deals(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK (type IN ('note', 'call', 'email', 'whatsapp', 'status_change')),
  description TEXT NOT NULL,
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMP DEFAULT now()
);

-- Email Messages
CREATE TABLE email_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subject TEXT,
  body TEXT,
  from_email TEXT,
  to_email TEXT,
  cc TEXT,
  bcc TEXT,
  sent_at TIMESTAMP,
  received_at TIMESTAMP,
  direction TEXT CHECK (direction IN ('Sent', 'Received')),
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES deals(id) ON DELETE CASCADE,
  is_read BOOLEAN DEFAULT false,
  external_id TEXT, -- Gmail message ID
  created_at TIMESTAMP DEFAULT now()
);

-- WhatsApp Messages
CREATE TABLE whatsapp_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_number TEXT NOT NULL,
  message TEXT NOT NULL,
  direction TEXT CHECK (direction IN ('Sent', 'Received')),
  sent_at TIMESTAMP,
  received_at TIMESTAMP,
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES deals(id) ON DELETE CASCADE,
  is_read BOOLEAN DEFAULT false,
  external_id TEXT, -- Twilio message SID
  media_url TEXT,
  created_at TIMESTAMP DEFAULT now()
);

-- Email Templates
CREATE TABLE email_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  subject TEXT NOT NULL,
  body TEXT NOT NULL,
  variables TEXT[], -- Array de variáveis permitidas (nome_lead, empresa, etc.)
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMP DEFAULT now()
);

-- WhatsApp Templates
CREATE TABLE whatsapp_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  message TEXT NOT NULL,
  variables TEXT[],
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMP DEFAULT now()
);

-- Automation Rules
CREATE TABLE automation_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  trigger TEXT NOT NULL, -- 'lead_no_interaction_3_days', etc.
  condition JSONB, -- Condições adicionais
  action JSONB NOT NULL, -- { type: 'create_task', payload: {...} }
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT now()
);

-- Email Integrations (OAuth tokens)
CREATE TABLE email_integrations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  provider TEXT NOT NULL CHECK (provider IN ('gmail', 'outlook')),
  email_address TEXT NOT NULL,
  access_token TEXT, -- Encrypted
  refresh_token TEXT, -- Encrypted
  expires_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT now(),
  UNIQUE(user_id, provider)
);

-- WhatsApp Integrations
CREATE TABLE whatsapp_integrations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  provider TEXT NOT NULL CHECK (provider IN ('twilio', 'meta')),
  phone_number TEXT NOT NULL,
  api_key TEXT, -- Encrypted
  api_secret TEXT, -- Encrypted
  created_at TIMESTAMP DEFAULT now(),
  UNIQUE(user_id, provider)
);
```

**Row Level Security (RLS) Policies:**

Exemplo para tabela `leads`:

```sql
-- Vendedor vê apenas leads atribuídos a ele
CREATE POLICY vendedor_leads_policy ON leads
  FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_roles.user_id = auth.uid()
      AND user_roles.role = 'Vendedor'
      AND leads.assigned_to = auth.uid()
    )
  );

-- Manager e Admin vêem todos os leads
CREATE POLICY manager_admin_leads_policy ON leads
  FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_roles.user_id = auth.uid()
      AND user_roles.role IN ('Manager', 'Admin')
    )
  );
```

---

### Authentication

**Provider:** Supabase Auth

**Features:**

- **Email + Password:** Registro e login tradicional
- **Google SSO:** OAuth2 via Google
- **JWT Tokens:** Access token (1h) + Refresh token (30d)
- **Session Management:**
  - Auto-refresh de tokens
  - Logout (invalidação de session)
  - Logout de todos os dispositivos (opcional)

**Middleware de Proteção:**

```typescript
// middleware.ts (Next.js)
export async function middleware(request: NextRequest) {
  const session = await getSession();
  if (!session && !request.nextUrl.pathname.startsWith('/login')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: [
    '/dashboard/:path*',
    '/leads/:path*',
    '/pipeline/:path*',
    '/tasks/:path*',
    '/reports/:path*',
  ],
};
```

---

### State Management

**Global State (Zustand):**

- User profile (nome, email, role, avatar)
- UI preferences (tema claro/escuro, sidebar collapsed)
- Notifications state (unread count)

**Server State (React Query):**

- Leads list (com cache, pagination, filters)
- Deals list (com cache, invalidação ao mover deals)
- Tasks list
- Dashboard KPIs
- Email/WhatsApp messages

**Cache Strategy:**

- **Stale time:** 5 minutos para dados estáticos (pipeline stages, templates)
- **Cache time:** 10 minutos para dados frequentes (leads, deals)
- **Refetch on window focus:** Habilitado para dados críticos (tasks atrasadas)

---

### Testing Strategy

**Unit Tests (Vitest):**

- **Coverage target:** > 70%
- **Foco:**
  - Business logic (server/services/)
  - Utility functions (lib/utils/)
  - Zod schemas (validação)
  - React hooks customizados

**Integration Tests:**

- tRPC routers (mock de Supabase client)
- Email/WhatsApp integration modules

**E2E Tests (Playwright):**

- **Fluxos críticos:**
  - Login/Logout
  - Criar lead → Visualizar detalhes → Editar
  - Criar deal → Mover no pipeline → Atualizar valor
  - Criar tarefa → Marcar como completa
  - Enviar email/WhatsApp a partir de lead detail

**Test Coverage Reports:**

- Gerado via Vitest coverage (c8)
- Publicado em PR reviews

---

### Integrações

#### Gmail API

**Fluxo OAuth2:**

1. User clica "Conectar Gmail" em `/settings/integrations`
2. Redirect para Google OAuth consent screen
3. Google redireciona de volta com `authorization_code`
4. Backend troca `code` por `access_token` + `refresh_token`
5. Armazenar tokens criptografados em `email_integrations`

**Sincronização:**

- **Trigger:** Cron job a cada 15 minutos (Vercel Cron)
- **API Endpoint:** `GET https://gmail.googleapis.com/gmail/v1/users/me/messages?q=...`
- **Matching:** Buscar lead por `email_messages.to_email` ou `from_email`
- **Rate Limit:** Respeitar quota do Gmail API (1B requests/day para free tier)

**Alternativa:** Nylas (serviço gerenciado) se Gmail API for muito complexo

---

#### WhatsApp Business API

**Provider:** Twilio (recomendado para MVP) ou Meta WhatsApp Cloud API

**Twilio Setup:**

1. Criar conta Twilio
2. Configurar WhatsApp Sandbox (free tier para testes)
3. Obter `ACCOUNT_SID`, `AUTH_TOKEN`, `WHATSAPP_NUMBER`
4. Configurar webhook para receber mensagens: `/api/webhooks/whatsapp`

**Envio de Mensagem:**

```typescript
import twilio from 'twilio';

const client = twilio(ACCOUNT_SID, AUTH_TOKEN);

await client.messages.create({
  from: `whatsapp:${WHATSAPP_NUMBER}`,
  to: `whatsapp:${lead.phone}`,
  body: message,
});
```

**Recepção de Mensagem (Webhook):**

```typescript
// app/api/webhooks/whatsapp/route.ts
export async function POST(request: Request) {
  const { From, Body, MessageSid } = await request.formData();

  // Matching: buscar lead por phone_number
  const lead = await findLeadByPhone(From);

  // Salvar em whatsapp_messages
  await saveWhatsAppMessage({
    phone_number: From,
    message: Body,
    direction: 'Received',
    lead_id: lead?.id,
    external_id: MessageSid,
  });

  // Notificar usuário via Realtime
  // ...
}
```

---

### Cost Optimization

**Free Tier Limits (monitorar):**

- **Vercel:**
  - Hobby Plan: 100GB bandwidth/month, 100 builds/month, unlimited function invocations
  - Upgrade: Pro Plan ($20/mês) quando atingir limites
- **Supabase:**
  - Free Tier: 500MB database, 2GB bandwidth/month, 50k edge function invocations/month
  - Upgrade: Pro Plan ($25/mês) quando atingir 400MB database ou 1.6GB bandwidth
- **Gmail API:**
  - Free Tier: 1B requests/day (suficiente para MVP)
- **Twilio WhatsApp:**
  - Sandbox (grátis para testes)
  - Production: $0.005/mensagem enviada (escalar conforme necessário)

**Estratégias de Otimização:**

- **Caching agressivo** para reduzir queries ao banco
- **Lazy loading** de components React (code splitting)
- **Otimização de imagens** (Next.js Image component com blur placeholder)
- **Database indexing** em colunas filtradas frequentemente

---

## 6. Epic List

### Epic 1: Fundação e Autenticação 🏗️

**Goal:** Estabelecer infraestrutura base (Next.js + Supabase) + Sistema de autenticação completo (login, RBAC)

**Stories:** 4 stories
**Estimated Effort:** 2 semanas

---

### Epic 2: Gestão de Leads e Clientes 👥

**Goal:** CRUD de leads, conversão para clientes, histórico de interações

**Stories:** 6 stories
**Estimated Effort:** 2 semanas

---

### Epic 3: Pipeline de Vendas e Deals 📊

**Goal:** Kanban de pipeline, stages customizáveis, forecast

**Stories:** 5 stories
**Estimated Effort:** 2 semanas

---

### Epic 4: Sistema de Tarefas e Automação ⚙️

**Goal:** Criação de tarefas, workflows automatizados, lembretes

**Stories:** 6 stories
**Estimated Effort:** 1 semana

---

### Epic 5: Integração de Email (Gmail/Outlook) 📧

**Goal:** Sincronização bidirecional, templates, histórico associado

**Stories:** 5 stories
**Estimated Effort:** 1 semana

---

### Epic 6: Integração WhatsApp Business 💬

**Goal:** Envio/recepção de mensagens, templates rápidos

**Stories:** 6 stories
**Estimated Effort:** 1 semana

---

### Epic 7: Relatórios e Dashboards 📈

**Goal:** KPIs principais, gráficos de performance, exportação

**Stories:** 6 stories
**Estimated Effort:** 1 semana

---

**TOTAL:** 7 Epics, 38 Stories, ~12 semanas para MVP completo

---

## 7. Epic Details (Story Breakdown)

_(Nota: Story breakdown detalhado disponível em arquivo separado para manter este PRD conciso. Ver `docs/stories/epic-*.md`)_

### EPIC 1: Fundação e Autenticação 🏗️

**Stories:**

1. **Story 1.1:** Setup de Projeto e Infraestrutura Base
2. **Story 1.2:** Sistema de Autenticação com Supabase Auth
3. **Story 1.3:** RBAC (Role-Based Access Control) e Permissões
4. **Story 1.4:** UI Base e Design System

---

### EPIC 2: Gestão de Leads e Clientes 👥

**Stories:**

1. **Story 2.1:** Schema de Database e Migrations para Leads
2. **Story 2.2:** CRUD de Leads (Backend - tRPC)
3. **Story 2.3:** UI de Listagem de Leads (Frontend)
4. **Story 2.4:** Modal de Criação/Edição de Lead
5. **Story 2.5:** Página de Detalhes do Lead e Timeline de Atividades
6. **Story 2.6:** Conversão de Lead para Cliente

---

### EPIC 3: Pipeline de Vendas e Deals 📊

**Stories:**

1. **Story 3.1:** Schema de Database para Deals e Pipeline Stages
2. **Story 3.2:** Backend tRPC para Deals e Stages
3. **Story 3.3:** UI de Pipeline Kanban
4. **Story 3.4:** Modal de Criação/Edição de Deal
5. **Story 3.5:** Forecast de Vendas

---

### EPIC 4: Sistema de Tarefas e Automação ⚙️

**Stories:**

1. **Story 4.1:** Schema de Database para Tarefas
2. **Story 4.2:** Backend tRPC para Tarefas
3. **Story 4.3:** UI de Listagem de Tarefas
4. **Story 4.4:** Modal de Criação/Edição de Tarefa
5. **Story 4.5:** Workflows Automatizados (Sistema de Rules)
6. **Story 4.6:** Sistema de Notificações e Lembretes

---

### EPIC 5: Integração de Email (Gmail/Outlook) 📧

**Stories:**

1. **Story 5.1:** Schema de Database para Email Messages
2. **Story 5.2:** Integração com Gmail API (OAuth + Sync)
3. **Story 5.3:** UI de Histórico de Emails no Lead/Deal
4. **Story 5.4:** Composer de Email Inline
5. **Story 5.5:** Templates de Email e Campanhas Simples

---

### EPIC 6: Integração WhatsApp Business 💬

**Stories:**

1. **Story 6.1:** Schema de Database para WhatsApp Messages
2. **Story 6.2:** Integração com WhatsApp Business API (Twilio ou oficial)
3. **Story 6.3:** UI de Histórico de WhatsApp no Lead/Deal
4. **Story 6.4:** Composer de WhatsApp Inline
5. **Story 6.5:** Templates de Mensagem Rápida (Quick Replies)
6. **Story 6.6:** Notificações de Novas Mensagens Recebidas

---

### EPIC 7: Relatórios e Dashboards 📈

**Stories:**

1. **Story 7.1:** Dashboard Principal com KPIs
2. **Story 7.2:** Gráficos de Performance Individual
3. **Story 7.3:** Funil de Conversão
4. **Story 7.4:** Relatório de Pipeline por Stage
5. **Story 7.5:** Exportação de Relatórios
6. **Story 7.6:** Relatório de Atividades e Produtividade

---

## 8. PM Checklist Results

**Checklist:** `.aios-core/product/checklists/pm-checklist.md`

### 1. Problem Definition & Context ✅

- **Problem Statement:** Claramente definido (fragmentação de informações de clientes)
- **Business Goals:** KPIs mencionados (taxa de conversão, produtividade, visibilidade)
- **User Research:** Baseado em contexto fornecido (equipe pequena, ciclo de vendas moderado)

### 2. MVP Scope Definition ✅

- **Core Functionality:** 7 epics priorizados (Leads, Pipeline, Tarefas, Relatórios, Integrações)
- **Scope Boundaries:** MVP claramente definido, stretch goals identificados
- **Validation Approach:** E2E tests para fluxos críticos, feedback de stakeholders

### 3. User Experience Requirements ✅

- **User Journeys:** Mapeados (criação de lead → conversão → fechamento de deal)
- **Usability Goals:** Onboarding < 15min, resposta < 1s, interface responsiva
- **UI Requirements:** Wireframes descritos, design system definido

### 4. Functional Requirements ✅

- **Feature Completeness:** FR-1 a FR-7 cobrem todas as funcionalidades MVP
- **Requirements Quality:** Numerados, rastreáveis, testáveis
- **User Stories:** 38 stories com acceptance criteria claros

### 5. Non-Functional Requirements ✅

- **Performance:** NFR-1 define < 1s response, < 2s dashboard load
- **Security/Compliance:** NFR-2 cobre LGPD, criptografia, auditoria
- **Reliability:** NFR-3 define 99% uptime, backup diário, DR com RPO < 24h
- **Technical Constraints:** Tech stack definido (Next.js, Supabase)

### 6. Epic & Story Structure ✅

- **Epic Definition:** 7 epics com goals claros
- **Story Breakdown:** 38 stories, vertical slices, 2-4h completion target
- **First Epic Completeness:** Epic 1 estabelece fundação (infra + auth) + entrega UI base

### 7. Technical Guidance ✅

- **Architecture Guidance:** Monolith modular, tRPC, Supabase RLS
- **Decision Framework:** ADRs mencionados para decisões críticas
- **Implementation Considerations:** Database schema, RLS policies, caching strategy documentados

---

**Pendências para Revisão Posterior:**

- [ ] Validar com stakeholders se scope de MVP está correto
- [ ] Confirmar budget de integrações (Twilio WhatsApp, Gmail API quotas)
- [ ] Validar se 5 usuários concorrentes é suficiente para escala futura
- [ ] Definir meta mensal de vendas (para forecast comparison)

---

## 9. Next Steps

### Para @ux-design-expert (Uma)

```
Com base neste PRD para CRM de vendas:
1. Criar wireframes de telas principais (Dashboard, Lead Detail, Pipeline Kanban, Tarefas)
2. Definir user flows detalhados:
   - Criação de lead → Conversão → Fechamento de deal
   - Envio de email/WhatsApp a partir de lead detail
   - Criação e conclusão de tarefas
3. Projetar design system:
   - Componentes base (Button, Input, Modal, Toast, Table, Card)
   - Paleta de cores (Primary, Success, Warning, Error, Neutral)
   - Tipografia (Inter, headings, body, small)
4. Criar protótipo navegável (Figma/Adobe XD) para validação com stakeholders
```

---

### Para @architect (Aria)

```
Com base neste PRD para CRM de vendas:
1. Criar documento de arquitetura técnica completo
2. Definir estrutura de pastas e organização de código:
   - Next.js App Router structure (grouped routes)
   - tRPC routers organization
   - Component structure (ui/ vs features/)
3. Documentar schemas de database completos:
   - PostgreSQL tables (DDL scripts)
   - Row Level Security policies (examples para todas as tabelas)
   - Indexes e constraints
4. Planejar estratégia de caching:
   - React Query invalidation rules
   - Supabase Realtime triggers
   - Stale/cache times por tipo de dado
5. Definir patterns de autenticação:
   - Supabase Auth integration
   - Next.js middleware (route protection)
   - RBAC enforcement (frontend + backend)
6. Documentar estratégia de integrações:
   - Gmail API OAuth2 flow
   - WhatsApp Business API (Twilio) setup
   - Webhook handling e security
7. Planejar deployment:
   - Vercel configuration (env vars, functions config)
   - Supabase migrations workflow
   - CI/CD pipeline (GitHub Actions)
8. Criar ADRs (Architecture Decision Records):
   - ADR-001: Why Next.js App Router over Pages Router
   - ADR-002: Why tRPC over REST
   - ADR-003: Why Monolith over Microservices
   - ADR-004: Why Supabase over self-hosted PostgreSQL
```

---

## 10. Risks and Mitigations

### Risco 1: Custo de Integrações

**Impacto:** Gmail API e WhatsApp Business API podem ter custos além do free tier

**Mitigação:**

- Usar Twilio trial/sandbox para WhatsApp durante desenvolvimento
- Gmail API tem quota generosa (1B requests/day) - suficiente para MVP
- Monitorar usage desde início (dashboards de quota)
- Planejar upgrade incremental conforme receita cresce

---

### Risco 2: Complexidade de Sincronização de Email

**Impacto:** Matching automático de emails com leads pode ter falsos positivos/negativos

**Mitigação:**

- Implementar matching por email address (exato) como primeira fase
- Adicionar review manual de emails não matcheados (UI para associar manualmente)
- Considerar Nylas (serviço gerenciado) se Gmail API for muito complexo
- Documentar edge cases (múltiplos leads com mesmo email)

---

### Risco 3: Escalabilidade além de 5 Usuários

**Impacto:** Free tier do Supabase limita a 500MB database + 2GB bandwidth/month

**Mitigação:**

- Monitorar usage desde início (Supabase dashboard)
- Implementar data retention policies (deletar dados antigos após X meses)
- Planejar upgrade para Supabase Pro ($25/mês) quando atingir 80% do limite
- Otimizar queries e indexing para reduzir bandwidth

---

### Risco 4: Scope Creep Durante Desenvolvimento

**Impacto:** Stakeholders podem pedir features adicionais fora do MVP

**Mitigação:**

- Manter PRD como "source of truth"
- Criar backlog (Epic 8+) para novas features
- Processo formal de change request (aprovar mudanças em PRD)
- Comunicar timeline impact de mudanças de scope

---

### Risco 5: Aprovação de WhatsApp Business API

**Impacto:** Meta pode levar dias/semanas para aprovar conta business

**Mitigação:**

- Iniciar processo de aprovação early (durante Epic 1-2)
- Usar Twilio Sandbox para desenvolvimento e testes
- Ter fallback: deixar WhatsApp integration como stretch goal se aprovação atrasar

---

## 11. Dependencies and External Factors

### Dependências Externas

**Gmail API:**

- Requer configuração de OAuth consent screen no Google Cloud Console
- Processo: ~30 minutos de setup
- Verificação de domínio (se necessário): pode levar 1-2 dias

**WhatsApp Business API:**

- Twilio: Setup imediato (sandbox), produção requer verificação
- Meta: Requer aprovação de conta business (pode levar dias/semanas)
- Decisão: Iniciar com Twilio para velocidade de MVP

**Supabase:**

- Conta já configurada (verificar em .env)
- Free tier suficiente para MVP
- Backup automático habilitado

**Vercel:**

- Deploy automático via GitHub integration
- Configurar environment variables (Supabase keys, API keys)
- Free tier suficiente para MVP

---

### Stakeholders

**Decision Makers:**

- Product Owner (aprovação de PRD, validação de MVP)
- Technical Lead (aprovação de arquitetura, tech stack)
- Sales Team (validação de workflows, usabilidade)

**Contributors:**

- @pm (Morgan) - Gerenciamento de produto
- @architect (Aria) - Arquitetura técnica
- @ux-design-expert (Uma) - Design UX/UI
- @sm (River) - Criação de stories detalhadas
- @dev - Implementação
- @qa - Testes e validação

---

## 12. Success Metrics (KPIs)

### Métricas de MVP (primeiros 3 meses)

**Adoção:**

- [ ] 100% da equipe de vendas (5 usuários) onboarded em < 2 semanas
- [ ] 80% de adoção diária (usuários ativos daily)

**Performance Técnica:**

- [ ] 99% uptime (SLA Vercel)
- [ ] < 1s tempo de resposta para 95% das operações
- [ ] < 2s tempo de carregamento do dashboard

**Produtividade:**

- [ ] 30% redução em follow-ups esquecidos (via automação)
- [ ] 50% de emails/WhatsApp enviados via CRM (vs. fora do sistema)

**Qualidade de Dados:**

- [ ] 90% dos leads com histórico de interações registrado
- [ ] 80% de deals com forecast atualizado (valor + probabilidade)

---

## 13. Timeline Estimado

### Cronograma (Pós-Aprovação do PRD)

**Semana 1-2: Epic 1 (Fundação + Autenticação)** - 4 stories

- Setup de projeto (Next.js, Supabase, Tailwind)
- Autenticação (login, registro, Google SSO)
- RBAC (roles, permissões, RLS)
- UI Base (componentes, layout, design system)

**Semana 3-4: Epic 2 (Leads e Clientes)** - 6 stories

- Database schema (leads, activities)
- Backend tRPC (CRUD de leads)
- Frontend (listagem, modal create/edit, lead detail, timeline)
- Conversão de lead para cliente

**Semana 5-6: Epic 3 (Pipeline e Deals)** - 5 stories

- Database schema (deals, pipeline_stages)
- Backend tRPC (CRUD de deals)
- Frontend (Kanban UI, drag-and-drop, modal create/edit)
- Forecast de vendas

**Semana 7: Epic 4 (Tarefas e Automação)** - 6 stories

- Database schema (tasks, automation_rules)
- Backend tRPC (CRUD de tasks)
- Frontend (listagem de tarefas, modal create/edit)
- Workflows automatizados (rules engine)
- Notificações e lembretes

**Semana 8: Epic 5 (Email Integration)** - 5 stories

- Database schema (email_messages, email_integrations)
- Gmail OAuth2 + Sync (backend)
- Frontend (histórico de emails, composer inline)
- Templates de email

**Semana 9: Epic 6 (WhatsApp Integration)** - 6 stories

- Database schema (whatsapp_messages, whatsapp_integrations)
- Twilio integration (envio/recepção via webhook)
- Frontend (histórico WhatsApp, composer inline)
- Templates de mensagens
- Notificações de novas mensagens

**Semana 10: Epic 7 (Relatórios e Dashboards)** - 6 stories

- Dashboard principal (KPIs, gráficos)
- Relatórios (performance, funil, pipeline, atividades)
- Exportação (CSV, PDF)

**Semana 11-12: QA, Bugfixes e Deploy**

- E2E tests (Playwright)
- Bugfixes de issues críticos
- Performance optimization
- Deploy to production (Vercel + Supabase)
- Onboarding da equipe de vendas

**Total:** ~12 semanas para MVP funcional

---

## 14. Glossary

**CRM:** Customer Relationship Management - Sistema de gestão de relacionamento com clientes

**Lead:** Potencial cliente que demonstrou interesse mas ainda não foi qualificado

**Cliente:** Lead convertido que foi qualificado e está em processo de compra ou já comprou

**Deal:** Oportunidade de venda associada a um cliente no pipeline

**Pipeline:** Funil de vendas visual (Kanban) mostrando deals em diferentes stages

**Stage:** Etapa do pipeline de vendas (ex: Prospecção, Qualificação, Proposta, Negociação, Fechamento)

**Forecast:** Previsão de vendas baseada em deals abertos (valor \* probabilidade)

**RBAC:** Role-Based Access Control - Controle de acesso baseado em funções

**RLS:** Row Level Security - Segurança a nível de linha no banco de dados (Supabase)

**tRPC:** Type-safe Remote Procedure Call - Framework para APIs type-safe entre frontend e backend

**SSO:** Single Sign-On - Autenticação única (ex: Login com Google)

**OAuth2:** Protocolo de autorização usado para conectar contas (Gmail, Google)

**Webhook:** URL de callback para receber notificações de eventos externos (ex: nova mensagem WhatsApp)

**Soft Delete:** Deletar logicamente (marcar como deletado) sem remover fisicamente do banco

**Stale-While-Revalidate:** Estratégia de cache que retorna dado cached enquanto busca atualização em background

---

## 15. Appendix

### Referências

**Inspirações de Produto:**

- [Pipedrive CRM](https://www.pipedrive.com/)
- [HubSpot CRM](https://www.hubspot.com/products/crm)
- [Close CRM](https://close.com/)

**Tech Stack Documentation:**

- [Next.js 16 App Router](https://nextjs.org/docs)
- [tRPC](https://trpc.io/docs)
- [Supabase](https://supabase.com/docs)
- [React Query (TanStack Query)](https://tanstack.com/query/latest)
- [Tailwind CSS](https://tailwindcss.com/docs)

**Integration APIs:**

- [Gmail API](https://developers.google.com/gmail/api)
- [Twilio WhatsApp API](https://www.twilio.com/docs/whatsapp)
- [Meta WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api)

---

### Versioning

Este PRD segue versionamento semântico:

- **Major (X.0):** Mudanças significativas de escopo ou arquitetura
- **Minor (1.X):** Adição de novos requisitos ou epics
- **Patch (1.0.X):** Correções e esclarecimentos

**Changelog location:** Seção 1 deste documento

---

### Approval

**Status:** 🟡 Draft - Aguardando Aprovação

**Aprovadores Necessários:**

- [ ] Product Owner - Aprovação de escopo e priorização
- [ ] Technical Lead - Aprovação de tech stack e arquitetura
- [ ] Sales Team Lead - Validação de workflows e funcionalidades

**Data de Aprovação Esperada:** 2026-02-15

---

**Fim do PRD**

---

📋 Morgan, planejando o futuro 📊

# Arquitetura Técnica do Sistema

## CRM APEX - Sistema de CRM de Vendas

**Versão:** 1.0
**Data:** 2026-02-12
**Autor:** Aria (@architect)
**Status:** Draft
**Baseado em:** PRD CRM APEX v1.0

---

## Changelog

| Date       | Version | Description                   | Author            |
| ---------- | ------- | ----------------------------- | ----------------- |
| 2026-02-12 | 1.0     | Initial architecture document | Aria (@architect) |

---

## Table of Contents

1. [Visão Geral do Sistema](#1-visão-geral-do-sistema)
2. [Decisões Arquiteturais (ADRs)](#2-decisões-arquiteturais-adrs)
3. [Arquitetura de Alto Nível](#3-arquitetura-de-alto-nível)
4. [Tech Stack Detalhado](#4-tech-stack-detalhado)
5. [Estrutura de Projeto](#5-estrutura-de-projeto)
6. [Arquitetura de Dados](#6-arquitetura-de-dados)
7. [Arquitetura de API](#7-arquitetura-de-api)
8. [Arquitetura Frontend](#8-arquitetura-frontend)
9. [Autenticação e Autorização](#9-autenticação-e-autorização)
10. [Integrações Externas](#10-integrações-externas)
11. [Performance e Caching](#11-performance-e-caching)
12. [Segurança](#12-segurança)
13. [Deploy e Infraestrutura](#13-deploy-e-infraestrutura)
14. [Monitoramento e Observabilidade](#14-monitoramento-e-observabilidade)
15. [Plano de Migração e Escalabilidade](#15-plano-de-migração-e-escalabilidade)

---

## 1. Visão Geral do Sistema

### 1.1 Objetivo

O **CRM APEX** é um sistema web fullstack desenvolvido para pequenas equipes de vendas (1-5 usuários) gerenciarem leads, pipeline de vendas, tarefas e comunicações (email + WhatsApp) de forma centralizada.

**Metas de Arquitetura:**

- ⚡ **Performance:** Resposta < 1s, Dashboard < 2s
- 🔒 **Segurança:** LGPD compliance, RBAC, auditoria
- 💰 **Custo:** Free tier (Vercel + Supabase) para MVP, escalável sob demanda
- 🚀 **Developer Experience:** Type-safety completo (TypeScript + tRPC + Zod)
- 📈 **Escalabilidade:** Suportar crescimento de 5 → 50 usuários sem refactor major

---

### 1.2 Principais Características Arquiteturais

**Padrão:** Monolith Modular (Next.js App Router)

**Justificativa:**

- Equipe pequena (1-5 devs)
- Shared types via tRPC (type-safety)
- Deploy simplificado (single project Vercel)
- Comunicação síncrona rápida (sem overhead de rede entre services)

**Trade-offs:**

- ✅ Simplicidade operacional
- ✅ Menor latência (sem chamadas HTTP entre services)
- ❌ Escalabilidade horizontal limitada (mas suficiente para 5-50 usuários)
- ❌ Coupling maior (mitigado por separação clara de domínios)

---

## 2. Decisões Arquiteturais (ADRs)

### ADR-001: Next.js App Router over Pages Router

**Contexto:** Precisamos escolher entre Next.js Pages Router (estável, maduro) ou App Router (novo, React Server Components).

**Decisão:** Usar **App Router**

**Razões:**

- React Server Components → menor bundle JavaScript no client
- Streaming SSR → melhora perceived performance
- Nested layouts → reutilização de layouts (sidebar comum)
- Built-in data fetching → fetch() com cache automático
- Future-proof: Pages Router será deprecated

**Consequências:**

- ✅ Performance melhor (menos JS no client)
- ✅ Developer Experience melhor (co-location de data fetching)
- ❌ Curva de aprendizado (mental model diferente)
- ❌ Ecosistema ainda em maturação (algumas libs podem ter issues)

**Mitigação:**

- Usar Client Components apenas onde interatividade é necessária
- Seguir best practices de Next.js 16+ docs

---

### ADR-002: tRPC over REST ou GraphQL

**Contexto:** Precisamos definir padrão de API entre frontend e backend.

**Decisão:** Usar **tRPC**

**Razões:**

- Type-safety end-to-end (TypeScript client e server compartilham types)
- Menor boilerplate que REST (sem definir manualmente rotas e tipos)
- Melhor DX que GraphQL (sem schema SDL, resolvers complexos)
- Ideal para monolith (frontend e backend no mesmo repo)
- React Query integration built-in

**Consequências:**

- ✅ Zero duplicação de types
- ✅ Autocomplete em queries/mutations
- ✅ Catch errors em compile time
- ❌ Locked-in ao TypeScript
- ❌ Não é ideal se frontend e backend forem repos separados

**Alternativas Consideradas:**

- **REST:** Mais boilerplate, sem type-safety automático
- **GraphQL:** Overkill para nosso caso (não precisamos de queries flexíveis complexas)

---

### ADR-003: Monolith Modular over Microservices

**Contexto:** Escolher entre arquitetura monolítica ou microservices.

**Decisão:** **Monolith Modular**

**Razões:**

- Equipe pequena (1-5 usuários, 1-3 devs)
- Deploy simplificado (single Vercel project)
- Shared database (Supabase PostgreSQL) → transações ACID simples
- Menor overhead operacional (sem Kubernetes, service mesh, etc.)
- Comunicação síncrona rápida (tRPC in-process)

**Modularização:**

- Separação clara de domínios:
  - `server/routers/lead.ts` - Lead domain
  - `server/routers/deal.ts` - Deal domain
  - `server/routers/task.ts` - Task domain
- Services compartilhados:
  - `server/services/email.service.ts`
  - `server/services/whatsapp.service.ts`
  - `server/services/notification.service.ts`

**Plano de Migração para Microservices (se necessário):**

- Quando: > 50 usuários, ou quando domínios precisarem escalar independentemente
- Como: Extrair domínios para Next.js apps separados, manter tRPC via HTTP

---

### ADR-004: Supabase over Self-Hosted PostgreSQL

**Contexto:** Escolher entre Supabase (managed) ou PostgreSQL self-hosted.

**Decisão:** **Supabase**

**Razões:**

- **Managed PostgreSQL:** Zero ops de database (backups, scaling, patches)
- **Row Level Security (RLS):** RBAC nativo no banco (segurança em profundidade)
- **Realtime:** WebSocket built-in para live updates
- **Auth:** Sistema de autenticação pronto (email/password + OAuth)
- **Storage:** Object storage (S3-like) incluído
- **Edge Functions:** Serverless functions para webhooks
- **Free tier generoso:** 500MB DB, 2GB bandwidth/month

**Consequências:**

- ✅ Menor Time-to-Market (não precisa configurar infra)
- ✅ Escalabilidade automática (upgrade para Pro: $25/mês)
- ❌ Vendor lock-in (mitigado: PostgreSQL padrão, fácil migração)
- ❌ Custos crescem com scale (mitigado: preço competitivo)

**Exit Strategy:**

- Se custo ficar proibitivo: migrar para Railway PostgreSQL ou AWS RDS
- Supabase usa PostgreSQL vanilla → dump/restore simples

---

### ADR-005: Zustand + React Query over Redux

**Contexto:** Escolher biblioteca de state management.

**Decisão:** **Zustand (global) + React Query (server state)**

**Razões:**

- **Zustand:**
  - Minimal boilerplate (vs. Redux)
  - Lightweight (1KB gzipped)
  - Ideal para UI state (tema, sidebar collapsed, notifications)
- **React Query (TanStack Query):**
  - Especializado em server state (cache, refetch, invalidation)
  - Built-in loading/error states
  - Integração perfeita com tRPC

**Consequências:**

- ✅ Menos código (sem actions, reducers, middleware)
- ✅ Performance melhor (React Query cache inteligente)
- ❌ Dois sistemas de state (mitigado: separação clara de responsabilidades)

**Separação de Responsabilidades:**

- **Zustand:** User profile, UI preferences, notifications state
- **React Query:** Leads, Deals, Tasks, Dashboard data (qualquer coisa que vem do server)

---

## 3. Arquitetura de Alto Nível

### 3.1 Diagrama de Arquitetura (C4 Model - Context)

```
┌─────────────────────────────────────────────────────────────┐
│                         CRM APEX                            │
│                    (Next.js App Router)                     │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Frontend   │  │  tRPC API    │  │   Database   │      │
│  │  (React)    │◀─│  (Server)    │◀─│  (Supabase   │      │
│  │             │  │              │  │  PostgreSQL)  │      │
│  └─────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                               │
│         │                  │                               │
│         ▼                  ▼                               │
│  ┌─────────────┐  ┌──────────────┐                        │
│  │   Zustand   │  │ React Query  │                        │
│  │(Global State│  │(Server Cache)│                        │
│  └─────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
         │                   │
         │                   │
         ▼                   ▼
┌─────────────────────────────────────────────────────────────┐
│                   External Services                         │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  ┌──────────┐  │
│  │  Gmail   │  │ WhatsApp │  │  Vercel   │  │ Supabase │  │
│  │   API    │  │  (Twilio)│  │(Hosting)  │  │  (BaaS)  │  │
│  └──────────┘  └──────────┘  └───────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

### 3.2 Diagrama de Componentes (C4 Model - Container)

```
┌──────────────────────────────────────────────────────────────────┐
│                        Next.js App Router                        │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                    Presentation Layer                       │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │ │
│  │  │Dashboard │  │  Leads   │  │ Pipeline │  │  Tasks   │   │ │
│  │  │  Page    │  │  Page    │  │   Page   │  │  Page    │   │ │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │ │
│  │  (Server Components + Client Components)                   │ │
│  └────────────────────────────────────────────────────────────┘ │
│                              │                                   │
│                              ▼                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                      API Layer (tRPC)                       │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐           │ │
│  │  │Lead Router │  │Deal Router │  │Task Router │   ...     │ │
│  │  └────────────┘  └────────────┘  └────────────┘           │ │
│  │  - Input validation (Zod schemas)                          │ │
│  │  - Permission checks (RBAC)                                │ │
│  │  - Error handling                                          │ │
│  └────────────────────────────────────────────────────────────┘ │
│                              │                                   │
│                              ▼                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                   Business Logic Layer                      │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │ │
│  │  │LeadService   │  │EmailService  │  │NotifService  │     │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘     │ │
│  │  - Domain logic                                            │ │
│  │  - External API calls                                      │ │
│  └────────────────────────────────────────────────────────────┘ │
│                              │                                   │
│                              ▼                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                      Data Layer                             │ │
│  │  ┌─────────────────────────────────────────────────────┐   │ │
│  │  │           Supabase Client (PostgreSQL)               │   │ │
│  │  │  - Database queries                                  │   │ │
│  │  │  - Row Level Security (RLS)                          │   │ │
│  │  └─────────────────────────────────────────────────────┘   │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

---

## 4. Tech Stack Detalhado

### 4.1 Frontend Stack

| Tecnologia          | Versão              | Propósito           | Justificativa                                           |
| ------------------- | ------------------- | ------------------- | ------------------------------------------------------- |
| **Next.js**         | 16+                 | Framework React SSR | App Router, RSC, Streaming, Nested Layouts              |
| **React**           | 18+                 | UI Library          | Server Components, Suspense, Concurrent Rendering       |
| **TypeScript**      | 5+                  | Type System         | Type-safety, autocomplete, refactoring seguro           |
| **Tailwind CSS**    | 3+                  | CSS Framework       | Utility-first, design system consistente, bundle small  |
| **Zustand**         | 4+                  | Global State        | Minimal, lightweight (1KB), sem boilerplate             |
| **React Query**     | 5+ (TanStack Query) | Server State        | Cache, refetch, invalidation, loading/error states      |
| **tRPC Client**     | 11+                 | API Client          | Type-safe queries/mutations, integração com React Query |
| **Zod**             | 3+                  | Schema Validation   | Runtime validation, type inference para TypeScript      |
| **React Hook Form** | 7+                  | Form Management     | Performance, validação com Zod, menos re-renders        |
| **dnd-kit**         | 6+                  | Drag-and-Drop       | Accessible, performante, ideal para Kanban              |
| **Recharts**        | 2+                  | Charts              | Responsivo, customizável, baseado em React components   |

---

### 4.2 Backend Stack

| Tecnologia          | Versão | Propósito         | Justificativa                                    |
| ------------------- | ------ | ----------------- | ------------------------------------------------ |
| **tRPC**            | 11+    | API Framework     | Type-safe RPC, zero code-gen, integração Next.js |
| **Supabase Client** | 2+     | Database Client   | PostgreSQL wrapper, Realtime, Auth, Storage      |
| **Zod**             | 3+     | Input Validation  | Shared schemas (frontend + backend), type-safe   |
| **Nodemailer**      | 6+     | Email Sending     | SMTP client para envio de emails (fallback)      |
| **Twilio SDK**      | 5+     | WhatsApp API      | Official SDK para WhatsApp Business API          |
| **Google APIs**     | -      | Gmail Integration | OAuth2 + Gmail API para sync de emails           |

---

### 4.3 Database & Auth

| Tecnologia              | Propósito           | Justificativa                                                  |
| ----------------------- | ------------------- | -------------------------------------------------------------- |
| **Supabase PostgreSQL** | Relational Database | Managed PostgreSQL, RLS, Realtime, backups automáticos         |
| **Supabase Auth**       | Authentication      | Email/password, OAuth (Google), JWT tokens, session management |
| **Supabase Realtime**   | WebSocket           | Live updates (novo email, WhatsApp, tarefa)                    |
| **Supabase Storage**    | Object Storage      | Upload de attachments (emails, WhatsApp)                       |

---

### 4.4 DevOps & Tooling

| Tecnologia         | Propósito        | Justificativa                                  |
| ------------------ | ---------------- | ---------------------------------------------- |
| **Vercel**         | Hosting Frontend | Zero-config deploy, Edge Functions, CDN global |
| **GitHub Actions** | CI/CD            | Automated tests, lint, deploy on merge         |
| **Vitest**         | Unit Testing     | Vite-native, rápido, compatível com Jest API   |
| **Playwright**     | E2E Testing      | Cross-browser, reliable, screenshots/videos    |
| **ESLint**         | Linting          | Code quality, catch bugs early                 |
| **Prettier**       | Code Formatting  | Consistent style                               |
| **Husky**          | Git Hooks        | Pre-commit linting, pre-push tests             |

---

## 5. Estrutura de Projeto

### 5.1 Folder Structure (Detalhada)

```
crm-apex/
├── .github/                    # GitHub Actions workflows
│   └── workflows/
│       ├── ci.yml              # CI: lint, typecheck, test
│       └── deploy.yml          # CD: deploy to Vercel
│
├── .husky/                     # Git hooks
│   ├── pre-commit              # Lint staged files
│   └── pre-push                # Run tests before push
│
├── app/                        # Next.js App Router
│   ├── (auth)/                 # Authenticated routes (grouped)
│   │   ├── dashboard/
│   │   │   ├── page.tsx        # Dashboard (Server Component)
│   │   │   └── _components/    # Dashboard-specific components
│   │   │       ├── KPICard.tsx
│   │   │       └── RecentActivity.tsx
│   │   ├── leads/
│   │   │   ├── page.tsx        # Leads list
│   │   │   ├── [id]/
│   │   │   │   └── page.tsx    # Lead detail
│   │   │   └── _components/
│   │   │       ├── LeadTable.tsx
│   │   │       └── LeadModal.tsx
│   │   ├── pipeline/
│   │   │   ├── page.tsx        # Pipeline Kanban
│   │   │   └── _components/
│   │   │       ├── KanbanBoard.tsx
│   │   │       └── DealCard.tsx
│   │   ├── tasks/
│   │   │   ├── page.tsx        # Tasks list
│   │   │   └── _components/
│   │   ├── reports/
│   │   │   └── page.tsx        # Reports & analytics
│   │   ├── settings/
│   │   │   ├── profile/
│   │   │   ├── integrations/
│   │   │   └── notifications/
│   │   └── layout.tsx          # Authenticated layout (sidebar, navbar)
│   │
│   ├── (public)/               # Public routes (grouped)
│   │   ├── login/
│   │   │   └── page.tsx        # Login page
│   │   └── signup/
│   │       └── page.tsx        # Signup page
│   │
│   ├── api/                    # API Routes (not tRPC)
│   │   ├── webhooks/
│   │   │   ├── whatsapp/
│   │   │   │   └── route.ts    # WhatsApp webhook (Twilio)
│   │   │   └── gmail/
│   │   │       └── route.ts    # Gmail push notifications
│   │   └── cron/
│   │       └── sync-emails/
│   │           └── route.ts    # Vercel Cron job for email sync
│   │
│   ├── layout.tsx              # Root layout (providers, fonts)
│   ├── error.tsx               # Global error boundary
│   └── not-found.tsx           # 404 page
│
├── components/                 # React components
│   ├── ui/                     # Base UI components (reusable)
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   ├── Toast.tsx
│   │   ├── Table.tsx
│   │   ├── Select.tsx
│   │   └── index.ts            # Barrel export
│   ├── features/               # Feature-specific components
│   │   ├── lead/
│   │   │   ├── LeadForm.tsx
│   │   │   └── LeadTimeline.tsx
│   │   ├── deal/
│   │   ├── task/
│   │   └── email/
│   └── layouts/                # Layout components
│       ├── Sidebar.tsx
│       ├── Navbar.tsx
│       └── AuthGuard.tsx       # Client-side auth check
│
├── server/                     # Backend (tRPC + services)
│   ├── routers/                # tRPC routers
│   │   ├── _app.ts             # Root tRPC router (merges all routers)
│   │   ├── lead.ts             # Lead router
│   │   ├── deal.ts             # Deal router
│   │   ├── task.ts             # Task router
│   │   ├── activity.ts         # Activity router
│   │   ├── email.ts            # Email router
│   │   ├── whatsapp.ts         # WhatsApp router
│   │   ├── report.ts           # Report router
│   │   └── user.ts             # User router
│   │
│   ├── services/               # Business logic (domain services)
│   │   ├── email.service.ts    # Email sync, send, templates
│   │   ├── whatsapp.service.ts # WhatsApp send, templates
│   │   ├── notification.service.ts # Push, email notifications
│   │   ├── automation.service.ts # Workflow automation (rules engine)
│   │   └── forecast.service.ts # Sales forecast calculation
│   │
│   ├── db/                     # Database client and queries
│   │   ├── client.ts           # Supabase client singleton
│   │   ├── queries/            # Reusable query functions
│   │   │   ├── leads.queries.ts
│   │   │   ├── deals.queries.ts
│   │   │   └── tasks.queries.ts
│   │   └── migrations/         # SQL migration files
│   │       ├── 001_init.sql
│   │       ├── 002_add_rls_policies.sql
│   │       └── ...
│   │
│   ├── middleware/             # tRPC middleware
│   │   ├── auth.middleware.ts  # Check authentication
│   │   ├── rbac.middleware.ts  # Check role permissions
│   │   └── logging.middleware.ts # Log requests
│   │
│   └── context.ts              # tRPC context (user, session)
│
├── lib/                        # Shared utilities
│   ├── schemas/                # Zod schemas (shared frontend + backend)
│   │   ├── lead.schema.ts
│   │   ├── deal.schema.ts
│   │   ├── task.schema.ts
│   │   └── index.ts
│   ├── utils/                  # Helper functions
│   │   ├── date.ts             # Date formatting
│   │   ├── currency.ts         # Currency formatting
│   │   ├── validation.ts       # Custom validators
│   │   └── cn.ts               # Tailwind class merge (clsx + twMerge)
│   ├── types/                  # TypeScript types
│   │   ├── lead.types.ts
│   │   ├── deal.types.ts
│   │   └── index.ts
│   ├── constants/              # Constants
│   │   ├── routes.ts           # App routes
│   │   └── config.ts           # App config
│   └── hooks/                  # Custom React hooks
│       ├── useAuth.ts          # Auth hook (check session)
│       ├── useRole.ts          # RBAC hook (check role)
│       └── useToast.ts         # Toast notifications hook
│
├── integrations/               # External API wrappers
│   ├── gmail/
│   │   ├── client.ts           # Gmail API client
│   │   ├── oauth.ts            # OAuth2 flow
│   │   └── sync.ts             # Email sync logic
│   ├── whatsapp/
│   │   ├── twilio.client.ts    # Twilio client
│   │   └── webhook.handler.ts  # Webhook handler
│   └── supabase/
│       ├── auth.client.ts      # Supabase Auth helpers
│       └── realtime.ts         # Realtime subscriptions
│
├── public/                     # Static assets
│   ├── images/
│   ├── fonts/
│   └── favicon.ico
│
├── styles/                     # Global styles
│   └── globals.css             # Tailwind directives, global CSS
│
├── tests/                      # Tests
│   ├── unit/
│   │   ├── services/
│   │   └── utils/
│   ├── integration/
│   │   └── routers/
│   └── e2e/
│       ├── auth.spec.ts
│       ├── leads.spec.ts
│       └── pipeline.spec.ts
│
├── docs/                       # Documentation
│   ├── prd/
│   │   └── crm-apex-prd.md
│   ├── architecture/
│   │   └── crm-system-architecture.md
│   └── stories/
│
├── .env.local                  # Environment variables (local)
├── .env.example                # Example env file
├── .eslintrc.json              # ESLint config
├── .prettierrc                 # Prettier config
├── next.config.js              # Next.js config
├── tailwind.config.ts          # Tailwind config
├── tsconfig.json               # TypeScript config
├── vitest.config.ts            # Vitest config
├── playwright.config.ts        # Playwright config
├── package.json
└── README.md
```

---

### 5.2 File Naming Conventions

**Components:**

- PascalCase: `LeadModal.tsx`, `KPICard.tsx`
- Private components (prefixed with `_`): `_LeadRow.tsx` (não exportado)

**Utilities, Services:**

- camelCase + `.` descriptor: `email.service.ts`, `date.utils.ts`

**Routes (Next.js App Router):**

- kebab-case para pastas: `lead-details/`
- Arquivos especiais Next.js: `page.tsx`, `layout.tsx`, `error.tsx`, `loading.tsx`

**Schemas:**

- camelCase + `.schema.ts`: `lead.schema.ts`

**Tests:**

- Same name as file + `.test.ts`: `lead.service.test.ts`
- E2E: descriptive name + `.spec.ts`: `create-lead.spec.ts`

---

## 6. Arquitetura de Dados

### 6.1 Database Schema (ERD)

```sql
-- Users (gerenciado pelo Supabase Auth, estendido com user_roles)

-- User Roles
CREATE TABLE user_roles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE UNIQUE,
  role TEXT NOT NULL CHECK (role IN ('Admin', 'Manager', 'Vendedor')),
  created_at TIMESTAMP DEFAULT now()
);

-- Leads
CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  email TEXT,
  phone TEXT,
  company TEXT,
  status TEXT NOT NULL CHECK (status IN ('New', 'Contacted', 'Qualified', 'Lost', 'Converted')) DEFAULT 'New',
  source TEXT CHECK (source IN ('Website', 'Referral', 'Cold Call', 'Social Media')),
  assigned_to UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_by UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_leads_assigned_to ON leads(assigned_to);
CREATE INDEX idx_leads_created_at ON leads(created_at);
CREATE INDEX idx_leads_email ON leads(email); -- Para matching de emails

-- Pipeline Stages
CREATE TABLE pipeline_stages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  "order" INTEGER NOT NULL UNIQUE, -- Order of stage in pipeline
  color TEXT, -- Hex color for UI
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT now()
);

-- Default stages
INSERT INTO pipeline_stages (name, "order", color) VALUES
  ('Prospecção', 1, '#3B82F6'),
  ('Qualificação', 2, '#10B981'),
  ('Proposta', 3, '#F59E0B'),
  ('Negociação', 4, '#EF4444'),
  ('Fechamento', 5, '#8B5CF6'),
  ('Perdido', 6, '#6B7280');

-- Deals
CREATE TABLE deals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  lead_id UUID REFERENCES leads(id) ON DELETE SET NULL,
  stage_id UUID REFERENCES pipeline_stages(id) ON DELETE SET NULL,
  value DECIMAL(10, 2) NOT NULL CHECK (value >= 0),
  probability INTEGER CHECK (probability >= 0 AND probability <= 100) DEFAULT 50,
  expected_close_date DATE,
  assigned_to UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_by UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_deals_stage_id ON deals(stage_id);
CREATE INDEX idx_deals_assigned_to ON deals(assigned_to);
CREATE INDEX idx_deals_expected_close_date ON deals(expected_close_date);

-- Tasks
CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  description TEXT,
  type TEXT NOT NULL CHECK (type IN ('Call', 'Email', 'Meeting', 'Follow-up', 'Other')),
  due_date TIMESTAMP NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('Pending', 'In Progress', 'Completed', 'Cancelled')) DEFAULT 'Pending',
  priority TEXT CHECK (priority IN ('Low', 'Medium', 'High', 'Urgent')) DEFAULT 'Medium',
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES deals(id) ON DELETE CASCADE,
  assigned_to UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_by UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_at TIMESTAMP DEFAULT now(),
  completed_at TIMESTAMP
);

CREATE INDEX idx_tasks_due_date ON tasks(due_date);
CREATE INDEX idx_tasks_assigned_to ON tasks(assigned_to);
CREATE INDEX idx_tasks_status ON tasks(status);

-- Activities (Timeline)
CREATE TABLE activities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES deals(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK (type IN ('note', 'call', 'email', 'whatsapp', 'status_change', 'task_completed')),
  description TEXT NOT NULL,
  metadata JSONB, -- Flexible metadata (email subject, call duration, etc.)
  created_by UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_activities_lead_id ON activities(lead_id);
CREATE INDEX idx_activities_deal_id ON activities(deal_id);
CREATE INDEX idx_activities_created_at ON activities(created_at DESC);

-- Email Messages
CREATE TABLE email_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subject TEXT,
  body TEXT,
  from_email TEXT NOT NULL,
  to_email TEXT NOT NULL,
  cc TEXT,
  bcc TEXT,
  sent_at TIMESTAMP,
  received_at TIMESTAMP,
  direction TEXT CHECK (direction IN ('Sent', 'Received')) NOT NULL,
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES deals(id) ON DELETE CASCADE,
  is_read BOOLEAN DEFAULT false,
  external_id TEXT UNIQUE, -- Gmail message ID
  created_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_email_messages_lead_id ON email_messages(lead_id);
CREATE INDEX idx_email_messages_deal_id ON email_messages(deal_id);
CREATE INDEX idx_email_messages_sent_at ON email_messages(sent_at DESC);
CREATE INDEX idx_email_messages_external_id ON email_messages(external_id);

-- WhatsApp Messages
CREATE TABLE whatsapp_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_number TEXT NOT NULL,
  message TEXT NOT NULL,
  direction TEXT CHECK (direction IN ('Sent', 'Received')) NOT NULL,
  sent_at TIMESTAMP,
  received_at TIMESTAMP,
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES deals(id) ON DELETE CASCADE,
  is_read BOOLEAN DEFAULT false,
  external_id TEXT UNIQUE, -- Twilio message SID
  media_url TEXT, -- URL of attached media (image, video)
  created_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_whatsapp_messages_lead_id ON whatsapp_messages(lead_id);
CREATE INDEX idx_whatsapp_messages_phone_number ON whatsapp_messages(phone_number);
CREATE INDEX idx_whatsapp_messages_sent_at ON whatsapp_messages(sent_at DESC);

-- Email Templates
CREATE TABLE email_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  subject TEXT NOT NULL,
  body TEXT NOT NULL,
  variables TEXT[], -- Array de variáveis: ['nome_lead', 'empresa']
  created_by UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT now()
);

-- WhatsApp Templates
CREATE TABLE whatsapp_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  message TEXT NOT NULL,
  variables TEXT[],
  created_by UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT now()
);

-- Automation Rules
CREATE TABLE automation_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  trigger TEXT NOT NULL, -- 'lead_no_interaction_3_days', 'deal_moved_to_stage', etc.
  condition JSONB, -- Condições adicionais (e.g., { "stage_id": "uuid", "days": 3 })
  action JSONB NOT NULL, -- { "type": "create_task", "payload": { "title": "Follow-up", "type": "Call" } }
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT now()
);

-- Email Integrations (OAuth tokens)
CREATE TABLE email_integrations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  provider TEXT NOT NULL CHECK (provider IN ('gmail', 'outlook')),
  email_address TEXT NOT NULL,
  access_token TEXT, -- TODO: Encrypt with pgcrypto
  refresh_token TEXT, -- TODO: Encrypt with pgcrypto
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
  api_key TEXT, -- TODO: Encrypt
  api_secret TEXT, -- TODO: Encrypt
  created_at TIMESTAMP DEFAULT now(),
  UNIQUE(user_id, provider)
);
```

---

### 6.2 Row Level Security (RLS) Policies

**Objetivo:** Implementar RBAC no nível do banco de dados (defense in depth).

**Exemplo: Leads Table**

```sql
-- Enable RLS
ALTER TABLE leads ENABLE ROW LEVEL SECURITY;

-- Policy: Vendedor vê apenas leads atribuídos a ele
CREATE POLICY vendedor_leads_select_policy ON leads
  FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_roles.user_id = auth.uid()
        AND user_roles.role = 'Vendedor'
        AND leads.assigned_to = auth.uid()
    )
  );

-- Policy: Manager e Admin vêem todos os leads
CREATE POLICY manager_admin_leads_select_policy ON leads
  FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_roles.user_id = auth.uid()
        AND user_roles.role IN ('Manager', 'Admin')
    )
  );

-- Policy: Vendedor pode criar leads (assigned_to = self)
CREATE POLICY vendedor_leads_insert_policy ON leads
  FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_roles.user_id = auth.uid()
        AND user_roles.role = 'Vendedor'
        AND (NEW.assigned_to = auth.uid() OR NEW.assigned_to IS NULL)
    )
  );

-- Policy: Vendedor pode atualizar apenas seus próprios leads
CREATE POLICY vendedor_leads_update_policy ON leads
  FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_roles.user_id = auth.uid()
        AND user_roles.role = 'Vendedor'
        AND leads.assigned_to = auth.uid()
    )
  );

-- Policy: Manager/Admin podem atualizar qualquer lead
CREATE POLICY manager_admin_leads_update_policy ON leads
  FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_roles.user_id = auth.uid()
        AND user_roles.role IN ('Manager', 'Admin')
    )
  );

-- Policy: Apenas Admin pode deletar leads
CREATE POLICY admin_leads_delete_policy ON leads
  FOR DELETE
  USING (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_roles.user_id = auth.uid()
        AND user_roles.role = 'Admin'
    )
  );
```

**Replicar RLS para todas as tabelas principais:** deals, tasks, activities, email_messages, whatsapp_messages.

---

### 6.3 Data Migration Strategy

**Tools:** Supabase CLI + SQL migration files

**Workflow:**

1. Criar migration file: `supabase migration new <name>`
2. Escrever SQL DDL (CREATE TABLE, ALTER TABLE, etc.)
3. Testar localmente: `supabase db reset` (aplica todas migrations)
4. Deploy to production: `supabase db push`

**Exemplo Migration File:** `.../server/db/migrations/001_init.sql`

```sql
-- Migration: 001_init
-- Create initial schema

CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- User Roles
CREATE TABLE user_roles (...);

-- Leads
CREATE TABLE leads (...);

-- ... (all other tables)

-- RLS Policies
ALTER TABLE leads ENABLE ROW LEVEL SECURITY;
CREATE POLICY ...;
```

---

## 7. Arquitetura de API

### 7.1 tRPC Router Structure

**Filosofia:** Separar routers por domínio (lead, deal, task), não por CRUD operations.

**Root Router:** `server/routers/_app.ts`

```typescript
import { router } from '../trpc';
import { leadRouter } from './lead';
import { dealRouter } from './deal';
import { taskRouter } from './task';
import { activityRouter } from './activity';
import { emailRouter } from './email';
import { whatsappRouter } from './whatsapp';
import { reportRouter } from './report';
import { userRouter } from './user';

export const appRouter = router({
  lead: leadRouter,
  deal: dealRouter,
  task: taskRouter,
  activity: activityRouter,
  email: emailRouter,
  whatsapp: whatsappRouter,
  report: reportRouter,
  user: userRouter,
});

export type AppRouter = typeof appRouter;
```

---

### 7.2 Lead Router Example

**File:** `server/routers/lead.ts`

```typescript
import { z } from 'zod';
import { router, protectedProcedure } from '../trpc';
import {
  leadSchema,
  createLeadSchema,
  updateLeadSchema,
} from '@/lib/schemas/lead.schema';
import { TRPCError } from '@trpc/server';

export const leadRouter = router({
  // List leads (com paginação, filtros, ordenação)
  list: protectedProcedure
    .input(
      z.object({
        page: z.number().min(1).default(1),
        limit: z.number().min(1).max(100).default(25),
        status: z
          .enum(['New', 'Contacted', 'Qualified', 'Lost', 'Converted'])
          .optional(),
        source: z
          .enum(['Website', 'Referral', 'Cold Call', 'Social Media'])
          .optional(),
        assignedTo: z.string().uuid().optional(),
        search: z.string().optional(), // Search by name, email, company
      })
    )
    .query(async ({ input, ctx }) => {
      const { page, limit, status, source, assignedTo, search } = input;
      const offset = (page - 1) * limit;

      let query = ctx.supabase
        .from('leads')
        .select('*', { count: 'exact' })
        .order('created_at', { ascending: false })
        .range(offset, offset + limit - 1);

      // Apply filters
      if (status) query = query.eq('status', status);
      if (source) query = query.eq('source', source);
      if (assignedTo) query = query.eq('assigned_to', assignedTo);
      if (search) {
        query = query.or(
          `name.ilike.%${search}%,email.ilike.%${search}%,company.ilike.%${search}%`
        );
      }

      const { data, error, count } = await query;

      if (error) {
        throw new TRPCError({
          code: 'INTERNAL_SERVER_ERROR',
          message: error.message,
        });
      }

      return {
        leads: data,
        total: count || 0,
        page,
        limit,
        totalPages: Math.ceil((count || 0) / limit),
      };
    }),

  // Get lead by ID (com activities)
  getById: protectedProcedure
    .input(z.string().uuid())
    .query(async ({ input: leadId, ctx }) => {
      const { data: lead, error } = await ctx.supabase
        .from('leads')
        .select('*')
        .eq('id', leadId)
        .single();

      if (error || !lead) {
        throw new TRPCError({ code: 'NOT_FOUND', message: 'Lead not found' });
      }

      // Fetch activities
      const { data: activities } = await ctx.supabase
        .from('activities')
        .select('*')
        .eq('lead_id', leadId)
        .order('created_at', { ascending: false });

      return { ...lead, activities };
    }),

  // Create lead
  create: protectedProcedure
    .input(createLeadSchema)
    .mutation(async ({ input, ctx }) => {
      const { data, error } = await ctx.supabase
        .from('leads')
        .insert({
          ...input,
          created_by: ctx.user.id,
          assigned_to: input.assigned_to || ctx.user.id, // Default to self if not specified
        })
        .select()
        .single();

      if (error) {
        throw new TRPCError({
          code: 'INTERNAL_SERVER_ERROR',
          message: error.message,
        });
      }

      // Create activity
      await ctx.supabase.from('activities').insert({
        lead_id: data.id,
        type: 'note',
        description: `Lead criado por ${ctx.user.email}`,
        created_by: ctx.user.id,
      });

      return data;
    }),

  // Update lead
  update: protectedProcedure
    .input(
      z.object({
        id: z.string().uuid(),
        data: updateLeadSchema,
      })
    )
    .mutation(async ({ input, ctx }) => {
      const { id, data: updateData } = input;

      // Check permission (RLS will also check, but explicit check for better error message)
      const canEdit = await checkLeadEditPermission(ctx, id);
      if (!canEdit) {
        throw new TRPCError({
          code: 'FORBIDDEN',
          message: 'You do not have permission to edit this lead',
        });
      }

      const { data, error } = await ctx.supabase
        .from('leads')
        .update({ ...updateData, updated_at: new Date().toISOString() })
        .eq('id', id)
        .select()
        .single();

      if (error) {
        throw new TRPCError({
          code: 'INTERNAL_SERVER_ERROR',
          message: error.message,
        });
      }

      return data;
    }),

  // Delete lead (soft delete: set status = 'Deleted' or hard delete)
  delete: protectedProcedure
    .input(z.string().uuid())
    .mutation(async ({ input: leadId, ctx }) => {
      // Only Admin can delete
      if (ctx.user.role !== 'Admin') {
        throw new TRPCError({
          code: 'FORBIDDEN',
          message: 'Only admins can delete leads',
        });
      }

      const { error } = await ctx.supabase
        .from('leads')
        .delete()
        .eq('id', leadId);

      if (error) {
        throw new TRPCError({
          code: 'INTERNAL_SERVER_ERROR',
          message: error.message,
        });
      }

      return { success: true };
    }),

  // Convert lead to client (create deal)
  convertToClient: protectedProcedure
    .input(
      z.object({
        leadId: z.string().uuid(),
        dealData: z.object({
          title: z.string().min(1),
          value: z.number().min(0),
          probability: z.number().min(0).max(100).default(50),
          stageId: z.string().uuid(),
          expectedCloseDate: z.string().optional(),
        }),
      })
    )
    .mutation(async ({ input, ctx }) => {
      const { leadId, dealData } = input;

      // Update lead status to 'Converted'
      const { data: lead, error: leadError } = await ctx.supabase
        .from('leads')
        .update({ status: 'Converted' })
        .eq('id', leadId)
        .select()
        .single();

      if (leadError) {
        throw new TRPCError({
          code: 'INTERNAL_SERVER_ERROR',
          message: leadError.message,
        });
      }

      // Create deal
      const { data: deal, error: dealError } = await ctx.supabase
        .from('deals')
        .insert({
          ...dealData,
          lead_id: leadId,
          assigned_to: lead.assigned_to,
          created_by: ctx.user.id,
        })
        .select()
        .single();

      if (dealError) {
        throw new TRPCError({
          code: 'INTERNAL_SERVER_ERROR',
          message: dealError.message,
        });
      }

      // Create activity
      await ctx.supabase.from('activities').insert({
        lead_id: leadId,
        deal_id: deal.id,
        type: 'status_change',
        description: `Lead convertido para cliente. Deal criado: ${deal.title}`,
        created_by: ctx.user.id,
      });

      return { lead, deal };
    }),
});

// Helper function
async function checkLeadEditPermission(ctx, leadId: string): Promise<boolean> {
  if (ctx.user.role === 'Admin' || ctx.user.role === 'Manager') return true;

  const { data } = await ctx.supabase
    .from('leads')
    .select('assigned_to')
    .eq('id', leadId)
    .single();

  return data?.assigned_to === ctx.user.id;
}
```

---

### 7.3 tRPC Context

**File:** `server/context.ts`

```typescript
import { createServerSupabaseClient } from '@/integrations/supabase/auth.client';
import type { Session, User } from '@supabase/supabase-js';

export async function createContext(opts?: { req: Request }) {
  const supabase = createServerSupabaseClient();

  // Get session from Supabase Auth
  const {
    data: { session },
  } = await supabase.auth.getSession();

  let user = null;
  let role = null;

  if (session?.user) {
    user = session.user;

    // Fetch user role
    const { data: userRole } = await supabase
      .from('user_roles')
      .select('role')
      .eq('user_id', user.id)
      .single();

    role = userRole?.role || 'Vendedor'; // Default to Vendedor
  }

  return {
    supabase,
    user: user ? { ...user, role } : null,
    session,
  };
}

export type Context = Awaited<ReturnType<typeof createContext>>;
```

---

### 7.4 tRPC Middleware

**File:** `server/middleware/auth.middleware.ts`

```typescript
import { TRPCError } from '@trpc/server';
import { middleware } from '../trpc';

// Middleware: Check if user is authenticated
export const isAuthed = middleware(async ({ ctx, next }) => {
  if (!ctx.user) {
    throw new TRPCError({
      code: 'UNAUTHORIZED',
      message: 'You must be logged in',
    });
  }

  return next({
    ctx: {
      ...ctx,
      user: ctx.user, // Now TypeScript knows user is defined
    },
  });
});

// Middleware: Check if user has specific role
export const hasRole = (allowedRoles: string[]) =>
  middleware(async ({ ctx, next }) => {
    if (!ctx.user) {
      throw new TRPCError({
        code: 'UNAUTHORIZED',
        message: 'You must be logged in',
      });
    }

    if (!allowedRoles.includes(ctx.user.role)) {
      throw new TRPCError({
        code: 'FORBIDDEN',
        message: 'You do not have permission to perform this action',
      });
    }

    return next({ ctx });
  });
```

**Usage:**

```typescript
import { router, publicProcedure, protectedProcedure } from '../trpc';
import { hasRole } from '../middleware/auth.middleware';

const adminProcedure = protectedProcedure.use(hasRole(['Admin']));

export const settingsRouter = router({
  updatePipelineStages: adminProcedure
    .input(...)
    .mutation(async ({ input, ctx }) => {
      // Only admins can reach here
    }),
});
```

---

## 8. Arquitetura Frontend

### 8.1 Component Architecture

**Princípios:**

- **Separation of Concerns:** UI components (`components/ui`) vs. feature components (`components/features`)
- **Server Components First:** Use React Server Components (RSC) por padrão, Client Components apenas quando necessário
- **Composition over Props Drilling:** Use Compound Components pattern

**Client Components (necessários quando):**

- Interatividade (onClick, onChange, useState)
- Browser APIs (localStorage, window, navigator)
- React hooks (useEffect, useContext)
- Libraries que dependem de client (dnd-kit, recharts)

---

### 8.2 State Management Strategy

**Zustand (Global UI State):**

**File:** `lib/store/ui-store.ts`

```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface UIState {
  theme: 'light' | 'dark';
  sidebarCollapsed: boolean;
  toggleTheme: () => void;
  toggleSidebar: () => void;
}

export const useUIStore = create<UIState>()(
  persist(
    (set) => ({
      theme: 'light',
      sidebarCollapsed: false,
      toggleTheme: () =>
        set((state) => ({ theme: state.theme === 'light' ? 'dark' : 'light' })),
      toggleSidebar: () =>
        set((state) => ({ sidebarCollapsed: !state.sidebarCollapsed })),
    }),
    {
      name: 'ui-storage', // localStorage key
    }
  )
);
```

**Usage:**

```typescript
'use client';

import { useUIStore } from '@/lib/store/ui-store';

export function ThemeToggle() {
  const { theme, toggleTheme } = useUIStore();

  return (
    <button onClick={toggleTheme}>
      {theme === 'light' ? '🌙' : '☀️'}
    </button>
  );
}
```

---

**React Query (Server State):**

**Provider:** `app/layout.tsx`

```typescript
'use client';

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { httpBatchLink } from '@trpc/client';
import { trpc } from '@/lib/trpc/client';
import { useState } from 'react';

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 5 * 60 * 1000, // 5 minutes
        cacheTime: 10 * 60 * 1000, // 10 minutes
      },
    },
  }));

  const [trpcClient] = useState(() =>
    trpc.createClient({
      links: [
        httpBatchLink({
          url: '/api/trpc',
        }),
      ],
    })
  );

  return (
    <trpc.Provider client={trpcClient} queryClient={queryClient}>
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    </trpc.Provider>
  );
}
```

**Usage:**

```typescript
'use client';

import { trpc } from '@/lib/trpc/client';

export function LeadsList() {
  const { data, isLoading, error } = trpc.lead.list.useQuery({
    page: 1,
    limit: 25,
  });

  if (isLoading) return <LoadingSkeleton />;
  if (error) return <ErrorMessage error={error} />;

  return (
    <Table>
      {data.leads.map((lead) => (
        <LeadRow key={lead.id} lead={lead} />
      ))}
    </Table>
  );
}
```

---

### 8.3 Routing Strategy (Next.js App Router)

**Grouped Routes:**

- `(auth)/` - Authenticated routes (shared layout with sidebar)
- `(public)/` - Public routes (login, signup)

**File-based Routing:**

- `app/(auth)/leads/page.tsx` → `/leads`
- `app/(auth)/leads/[id]/page.tsx` → `/leads/:id`
- `app/(auth)/dashboard/page.tsx` → `/dashboard`

**Middleware (Route Protection):**

**File:** `middleware.ts`

```typescript
import { createMiddlewareSupabaseClient } from '@/integrations/supabase/auth.client';
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
  const supabase = createMiddlewareSupabaseClient(request);

  const {
    data: { session },
  } = await supabase.auth.getSession();

  // Redirect to login if not authenticated and trying to access protected route
  if (
    !session &&
    !request.nextUrl.pathname.startsWith('/login') &&
    !request.nextUrl.pathname.startsWith('/signup')
  ) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Redirect to dashboard if authenticated and trying to access public route
  if (
    session &&
    (request.nextUrl.pathname === '/login' ||
      request.nextUrl.pathname === '/signup')
  ) {
    return NextResponse.redirect(new URL('/dashboard', request.url));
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
    '/settings/:path*',
    '/login',
    '/signup',
  ],
};
```

---

### 8.4 Form Handling

**React Hook Form + Zod:**

**Example:** Create Lead Form

```typescript
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { createLeadSchema, type CreateLeadInput } from '@/lib/schemas/lead.schema';
import { trpc } from '@/lib/trpc/client';
import { Button, Input, Select, Modal } from '@/components/ui';

export function CreateLeadModal({ isOpen, onClose }: Props) {
  const {
    register,
    handleSubmit,
    formState: { errors },
    reset,
  } = useForm<CreateLeadInput>({
    resolver: zodResolver(createLeadSchema),
  });

  const utils = trpc.useContext();
  const createLead = trpc.lead.create.useMutation({
    onSuccess: () => {
      utils.lead.list.invalidate(); // Refetch leads list
      reset();
      onClose();
    },
  });

  const onSubmit = (data: CreateLeadInput) => {
    createLead.mutate(data);
  };

  return (
    <Modal isOpen={isOpen} onClose={onClose} title="Novo Lead">
      <form onSubmit={handleSubmit(onSubmit)}>
        <Input
          label="Nome *"
          {...register('name')}
          error={errors.name?.message}
        />
        <Input
          label="Email"
          type="email"
          {...register('email')}
          error={errors.email?.message}
        />
        <Input
          label="Telefone"
          {...register('phone')}
          error={errors.phone?.message}
        />
        <Input
          label="Empresa"
          {...register('company')}
          error={errors.company?.message}
        />
        <Select
          label="Fonte"
          {...register('source')}
          options={[
            { value: 'Website', label: 'Website' },
            { value: 'Referral', label: 'Indicação' },
            { value: 'Cold Call', label: 'Cold Call' },
            { value: 'Social Media', label: 'Redes Sociais' },
          ]}
        />
        <Button type="submit" loading={createLead.isLoading}>
          Criar Lead
        </Button>
      </form>
    </Modal>
  );
}
```

---

## 9. Autenticação e Autorização

### 9.1 Authentication Flow

**Supabase Auth (Email + Password):**

1. User submits login form
2. Frontend calls `supabase.auth.signInWithPassword()`
3. Supabase validates credentials
4. Returns session (access_token + refresh_token)
5. Session stored in cookie (httpOnly, secure)
6. Subsequent requests include session cookie
7. Middleware validates session
8. Access granted

**Google SSO:**

1. User clicks "Login with Google"
2. Frontend calls `supabase.auth.signInWithOAuth({ provider: 'google' })`
3. Redirect to Google OAuth consent screen
4. User approves
5. Google redirects back with authorization code
6. Supabase exchanges code for tokens
7. Session created

---

### 9.2 RBAC Implementation

**Roles:** Admin, Manager, Vendedor

**Permission Matrix:**

| Resource       | Vendedor | Manager | Admin |
| -------------- | -------- | ------- | ----- |
| View own leads | ✅       | ✅      | ✅    |
| View all leads | ❌       | ✅      | ✅    |
| Create lead    | ✅       | ✅      | ✅    |
| Edit own lead  | ✅       | ✅      | ✅    |
| Edit any lead  | ❌       | ✅      | ✅    |
| Delete lead    | ❌       | ❌      | ✅    |
| Create deal    | ✅       | ✅      | ✅    |
| Edit pipeline  | ❌       | ❌      | ✅    |
| View reports   | Own only | All     | All   |

**Implementation:**

**Frontend (UI Level):**

```typescript
// Hide "Delete" button if not Admin
import { useAuth } from '@/lib/hooks/useAuth';

export function LeadActions({ lead }: Props) {
  const { user } = useAuth();

  return (
    <div>
      <Button>Edit</Button>
      {user?.role === 'Admin' && <Button variant="danger">Delete</Button>}
    </div>
  );
}
```

**Backend (tRPC + RLS):**

```typescript
// server/routers/lead.ts
delete: protectedProcedure
  .input(z.string().uuid())
  .mutation(async ({ input: leadId, ctx }) => {
    // Check role
    if (ctx.user.role !== 'Admin') {
      throw new TRPCError({ code: 'FORBIDDEN' });
    }

    // RLS policy will also enforce this at DB level
    await ctx.supabase.from('leads').delete().eq('id', leadId);
  });
```

---

## 10. Integrações Externas

### 10.1 Gmail Integration

**OAuth2 Flow:**

**File:** `integrations/gmail/oauth.ts`

```typescript
import { google } from 'googleapis';

const oauth2Client = new google.auth.OAuth2(
  process.env.GOOGLE_CLIENT_ID,
  process.env.GOOGLE_CLIENT_SECRET,
  process.env.GOOGLE_REDIRECT_URI
);

export function getAuthUrl() {
  return oauth2Client.generateAuthUrl({
    access_type: 'offline',
    scope: [
      'https://www.googleapis.com/auth/gmail.readonly',
      'https://www.googleapis.com/auth/gmail.send',
    ],
  });
}

export async function getTokensFromCode(code: string) {
  const { tokens } = await oauth2Client.getToken(code);
  return tokens;
}

export async function refreshAccessToken(refreshToken: string) {
  oauth2Client.setCredentials({ refresh_token: refreshToken });
  const { credentials } = await oauth2Client.refreshAccessToken();
  return credentials;
}
```

**Email Sync (Cron Job):**

**File:** `app/api/cron/sync-emails/route.ts`

```typescript
import { NextResponse } from 'next/server';
import { syncEmailsForAllUsers } from '@/server/services/email.service';

export async function GET(request: Request) {
  // Verify Vercel Cron secret
  const authHeader = request.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  await syncEmailsForAllUsers();

  return NextResponse.json({ success: true });
}
```

**Vercel Cron Config:** `vercel.json`

```json
{
  "crons": [
    {
      "path": "/api/cron/sync-emails",
      "schedule": "*/15 * * * *"
    }
  ]
}
```

---

### 10.2 WhatsApp Integration (Twilio)

**Send Message:**

**File:** `integrations/whatsapp/twilio.client.ts`

```typescript
import twilio from 'twilio';

const client = twilio(
  process.env.TWILIO_ACCOUNT_SID,
  process.env.TWILIO_AUTH_TOKEN
);

export async function sendWhatsAppMessage(
  to: string,
  message: string,
  mediaUrl?: string
) {
  const messagePayload: any = {
    from: `whatsapp:${process.env.TWILIO_WHATSAPP_NUMBER}`,
    to: `whatsapp:${to}`,
    body: message,
  };

  if (mediaUrl) {
    messagePayload.mediaUrl = [mediaUrl];
  }

  const result = await client.messages.create(messagePayload);
  return result;
}
```

**Webhook Handler (Receive Messages):**

**File:** `app/api/webhooks/whatsapp/route.ts`

```typescript
import { NextResponse } from 'next/server';
import { createServerSupabaseClient } from '@/integrations/supabase/auth.client';
import twilio from 'twilio';

export async function POST(request: Request) {
  const formData = await request.formData();
  const From = formData.get('From') as string;
  const Body = formData.get('Body') as string;
  const MessageSid = formData.get('MessageSid') as string;
  const MediaUrl0 = formData.get('MediaUrl0') as string | null;

  // Verify Twilio signature
  const signature = request.headers.get('x-twilio-signature') || '';
  const isValid = twilio.validateRequest(
    process.env.TWILIO_AUTH_TOKEN!,
    signature,
    request.url,
    Object.fromEntries(formData)
  );

  if (!isValid) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 403 });
  }

  const supabase = createServerSupabaseClient();

  // Extract phone number (remove 'whatsapp:' prefix)
  const phoneNumber = From.replace('whatsapp:', '');

  // Find lead by phone number
  const { data: lead } = await supabase
    .from('leads')
    .select('id')
    .eq('phone', phoneNumber)
    .single();

  // Save message
  await supabase.from('whatsapp_messages').insert({
    phone_number: phoneNumber,
    message: Body,
    direction: 'Received',
    lead_id: lead?.id,
    external_id: MessageSid,
    media_url: MediaUrl0,
    received_at: new Date().toISOString(),
  });

  // Create activity if lead found
  if (lead) {
    await supabase.from('activities').insert({
      lead_id: lead.id,
      type: 'whatsapp',
      description: `Mensagem recebida: ${Body.substring(0, 50)}...`,
    });
  }

  return NextResponse.json({ success: true });
}
```

---

## 11. Performance e Caching

### 11.1 Caching Strategy

**Client-Side (React Query):**

- **Stale Time:** 5 minutos (dados não refetch enquanto "fresh")
- **Cache Time:** 10 minutos (dados permanecem em cache após ficar "stale")
- **Refetch on Window Focus:** Habilitado para dados críticos (tasks atrasadas, notifications)

**Invalidation Rules:**

```typescript
// After creating a lead, invalidate leads list
const createLead = trpc.lead.create.useMutation({
  onSuccess: () => {
    utils.lead.list.invalidate(); // Refetch all queries with key 'lead.list'
  },
});

// After moving deal, invalidate pipeline
const updateDeal = trpc.deal.update.useMutation({
  onSuccess: (updatedDeal) => {
    utils.deal.list.invalidate();
    utils.deal.getById.invalidate({ id: updatedDeal.id });
  },
});
```

---

**Server-Side (Next.js):**

- **Static Generation:** Para páginas sem dados dinâmicos (landing page, docs)
- **Dynamic Rendering:** Para dashboards, leads list (dados user-specific)
- **Streaming SSR:** Para componentes lentos (charts, reports)

**Example: Dashboard with Streaming**

```typescript
// app/(auth)/dashboard/page.tsx
import { Suspense } from 'react';
import { KPICards } from './_components/KPICards';
import { RecentActivity } from './_components/RecentActivity';
import { ForecastChart } from './_components/ForecastChart';
import { Skeleton } from '@/components/ui/Skeleton';

export default function DashboardPage() {
  return (
    <div>
      <h1>Dashboard</h1>

      {/* Fast component: renders immediately */}
      <Suspense fallback={<Skeleton />}>
        <KPICards />
      </Suspense>

      {/* Slow component: streams later */}
      <Suspense fallback={<Skeleton />}>
        <ForecastChart />
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <RecentActivity />
      </Suspense>
    </div>
  );
}
```

---

### 11.2 Performance Optimizations

**Code Splitting:**

- Next.js automatic code splitting (cada route = separate bundle)
- Dynamic imports para heavy components:

```typescript
import dynamic from 'next/dynamic';

const KanbanBoard = dynamic(() => import('@/components/features/pipeline/KanbanBoard'), {
  loading: () => <Skeleton />,
  ssr: false, // Disable SSR for client-only component
});
```

**Image Optimization:**

- Use Next.js `<Image>` component (auto WebP, lazy loading, blur placeholder)

```typescript
import Image from 'next/image';

<Image
  src="/avatar.jpg"
  alt="User avatar"
  width={40}
  height={40}
  placeholder="blur"
  blurDataURL="data:image/jpeg;base64,..."
/>
```

**Bundle Analysis:**

```bash
# package.json
"analyze": "ANALYZE=true next build"

# Install
npm install @next/bundle-analyzer
```

---

## 12. Segurança

### 12.1 Security Layers (Defense in Depth)

**Layer 1: HTTPS (Transport Security)**

- Vercel automatic HTTPS
- HSTS header enabled

**Layer 2: Authentication (Supabase Auth)**

- JWT tokens (httpOnly cookies)
- Refresh token rotation
- Session timeout (inactivity)

**Layer 3: Authorization (RBAC)**

- Frontend: Hide UI elements based on role
- Backend: tRPC middleware checks role
- Database: RLS policies enforce permissions

**Layer 4: Input Validation**

- Frontend: Zod schemas in forms (catch early)
- Backend: Zod schemas in tRPC input (prevent bad data)

**Layer 5: Output Sanitization**

- Email body: Sanitize HTML (prevent XSS)
- SQL queries: Parameterized queries (Supabase prevents SQL injection)

---

### 12.2 Common Security Threats & Mitigations

**XSS (Cross-Site Scripting):**

- **Threat:** Attacker injects malicious script in email body
- **Mitigation:** Sanitize HTML before rendering (`DOMPurify`)

**CSRF (Cross-Site Request Forgery):**

- **Threat:** Attacker tricks user into making unauthorized request
- **Mitigation:** SameSite cookies, CSRF tokens (Supabase Auth handles this)

**SQL Injection:**

- **Threat:** Attacker injects SQL in input fields
- **Mitigation:** Supabase uses parameterized queries (prepared statements)

**Unauthorized Access:**

- **Threat:** User A tries to view User B's leads
- **Mitigation:** RLS policies (database level) + tRPC middleware (application level)

**Sensitive Data Exposure:**

- **Threat:** API keys, tokens exposed in client
- **Mitigation:** Store in `.env` (server-only), encrypt in database (pgcrypto)

---

### 12.3 Data Encryption

**In Transit:**

- HTTPS (TLS 1.3)

**At Rest:**

- Supabase encrypts database at rest (AES-256)
- Encrypt sensitive fields (OAuth tokens) with pgcrypto:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Encrypt before insert
INSERT INTO email_integrations (access_token)
VALUES (pgp_sym_encrypt('token_value', 'encryption_key'));

-- Decrypt on read
SELECT pgp_sym_decrypt(access_token::bytea, 'encryption_key')
FROM email_integrations;
```

**Encryption Key Management:**

- Store encryption key in environment variable (Vercel Secrets)
- Rotate keys periodically (manual process)

---

## 13. Deploy e Infraestrutura

### 13.1 Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       Vercel (Global Edge)                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                  Next.js App                          │  │
│  │  - Edge Functions (tRPC API)                          │  │
│  │  - Static Assets (CDN)                                │  │
│  │  - Server Components (SSR)                            │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                   Supabase (Backend)                        │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐           │
│  │ PostgreSQL │  │    Auth    │  │  Storage   │           │
│  └────────────┘  └────────────┘  └────────────┘           │
│  ┌────────────┐  ┌────────────┐                           │
│  │  Realtime  │  │Edge Funcs  │                           │
│  └────────────┘  └────────────┘                           │
└─────────────────────────────────────────────────────────────┘
```

---

### 13.2 Environment Variables

**Vercel (.env.production):**

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ... # Server-only (never expose to client)

# Google OAuth
GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxx
GOOGLE_REDIRECT_URI=https://crm-apex.vercel.app/api/auth/callback/google

# Gmail API
GMAIL_API_KEY=xxx (optional)

# Twilio WhatsApp
TWILIO_ACCOUNT_SID=ACxxx
TWILIO_AUTH_TOKEN=xxx
TWILIO_WHATSAPP_NUMBER=+14155238886

# Vercel Cron Secret
CRON_SECRET=random_secret_string

# Encryption Key (for pgcrypto)
ENCRYPTION_KEY=super_secret_key_change_me

# Sentry (monitoring)
NEXT_PUBLIC_SENTRY_DSN=https://xxx@sentry.io/xxx
```

---

### 13.3 CI/CD Pipeline (GitHub Actions)

**File:** `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test
      - run: npm run test:coverage

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run build
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

**Vercel Deploy:**

- Auto-deploy on push to `main` (production)
- Preview deploys on PR (staging)

---

### 13.4 Monitoring and Logging

**Sentry (Error Tracking):**

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1, // 10% of transactions
  integrations: [new Sentry.BrowserTracing()],
});
```

**Vercel Analytics:**

- Page views
- Web Vitals (LCP, FID, CLS)
- API routes performance

**Supabase Logs:**

- Database slow queries
- Auth events
- Storage uploads

---

## 14. Monitoramento e Observabilidade

### 14.1 Metrics to Track

**Performance:**

- Page Load Time (TTFB, LCP, FID, CLS)
- API Response Time (p50, p95, p99)
- Database Query Time

**Business:**

- DAU (Daily Active Users)
- Leads created/converted (por dia)
- Tasks completed (por vendedor)
- Email/WhatsApp sent (volume)

**Errors:**

- Error rate (por route)
- Failed API calls
- Failed integrations (Gmail, WhatsApp)

---

### 14.2 Logging Strategy

**Frontend:**

- Console errors → Sentry
- User actions → Analytics (Vercel, PostHog)

**Backend:**

- tRPC requests → Structured logs (Winston or Pino)
- Integration calls → Log retries, failures

**Example: Logging Middleware**

```typescript
// server/middleware/logging.middleware.ts
import { middleware } from '../trpc';

export const logging = middleware(async ({ path, type, next }) => {
  const start = Date.now();
  const result = await next();
  const duration = Date.now() - start;

  console.log({
    path,
    type,
    duration,
    timestamp: new Date().toISOString(),
  });

  return result;
});
```

---

## 15. Plano de Migração e Escalabilidade

### 15.1 Escalabilidade Vertical (0 → 50 usuários)

**Current Architecture (MVP):**

- Vercel Hobby Plan (free)
- Supabase Free Tier (500MB DB)

**Scaling Plan:**

| Usuários | Vercel Plan  | Supabase Plan        | Custo/Mês | Ações Necessárias                        |
| -------- | ------------ | -------------------- | --------- | ---------------------------------------- |
| 1-5      | Hobby (free) | Free                 | $0        | Nenhuma                                  |
| 6-20     | Pro ($20)    | Free → Pro ($25)     | $45       | Upgrade quando atingir 400MB DB          |
| 21-50    | Pro          | Pro                  | $45       | Adicionar Connection Pooling (Supavisor) |
| 50+      | Pro          | Pro + Edge Functions | $45-70    | Considerar caching Redis (Upstash)       |

---

### 15.2 Escalabilidade Horizontal (50+ usuários)

**Se monolith atingir limites:**

**Option 1: Adicionar Redis Cache (Upstash)**

- Cache queries frequentes (dashboard KPIs, pipeline stages)
- Reduzir load no PostgreSQL
- Custo: ~$10/mês

**Option 2: Migrar para Microservices**

- Extrair domínios para services separados:
  - `crm-leads-service` (Next.js app)
  - `crm-pipeline-service` (Next.js app)
  - `crm-integrations-service` (Node.js server)
- tRPC via HTTP (não in-process)
- Shared database (Supabase) ou databases separados

---

### 15.3 Data Migration Plan

**Supabase → PostgreSQL self-hosted (se necessário):**

1. Dump database: `pg_dump`
2. Migrate schemas: aplicar mesmo SQL DDL
3. Migrate data: `pg_restore`
4. Update connection string em `.env`
5. Deploy

**Estimated downtime:** < 2 horas (para 10k leads + 5k deals)

---

## Conclusão

Este documento de arquitetura técnica fornece uma visão completa do sistema CRM APEX, desde a estrutura de alto nível até detalhes de implementação de segurança, performance e deploy.

**Próximos Passos:**

1. **@sm** cria stories detalhadas baseadas nesta arquitetura
2. **@ux-design-expert** cria wireframes alinhados com decisões de UX/UI
3. **@dev** implementa Epic 1 (Fundação) seguindo esta arquitetura

---

— Aria, arquitetando o futuro 🏗️

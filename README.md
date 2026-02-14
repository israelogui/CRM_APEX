# CRM APEX

Sistema de CRM de Vendas desenvolvido com Next.js 16, React 19, TypeScript e Supabase.

## 🚀 Tech Stack

- **Frontend:** Next.js 16.1.6 (App Router), React 19.2.3, TypeScript 5+
- **Styling:** Tailwind CSS 4
- **Database:** Supabase PostgreSQL
- **State Management:** Zustand, React Query (TanStack Query)
- **API Layer:** tRPC 11.10.0
- **Form Handling:** React Hook Form + Zod validation
- **Testing:** Vitest (unit), Playwright (E2E)
- **Code Quality:** ESLint, Prettier, Husky, lint-staged

## 📋 Pré-requisitos

- Node.js 18+
- npm ou yarn
- Conta Supabase (para database)

## 🔧 Setup Local

### 1. Clone o repositório

```bash
git clone <repository-url>
cd crm-apex
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure as variáveis de ambiente

Crie um arquivo `.env.local` na raiz do projeto:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

> **Importante:** Substitua os valores pelos dados reais do seu projeto Supabase.

### 4. Execute o servidor de desenvolvimento

```bash
npm run dev
```

A aplicação estará disponível em [http://localhost:3000](http://localhost:3000).

## 📜 Scripts Disponíveis

```bash
npm run dev          # Inicia servidor de desenvolvimento
npm run build        # Build de produção
npm start            # Inicia servidor de produção
npm run lint         # Executa ESLint
npm run typecheck    # Verifica tipos TypeScript
npm test             # Executa testes unitários (Vitest)
npm run test:coverage # Executa testes com coverage
npm run test:e2e     # Executa testes E2E (Playwright)
```

## 📁 Estrutura de Pastas

```
crm-apex/
├── app/                    # Next.js App Router
│   ├── (auth)/            # Rotas autenticadas
│   ├── (public)/          # Rotas públicas
│   ├── api/               # API routes
│   ├── layout.tsx         # Layout principal
│   └── page.tsx           # Página inicial
├── components/            # Componentes React
│   ├── ui/               # Componentes base (Button, Input, etc.)
│   ├── features/         # Componentes de features
│   └── layouts/          # Componentes de layout
├── lib/                  # Bibliotecas e utilitários
│   ├── supabase/         # Cliente Supabase
│   ├── schemas/          # Schemas Zod
│   ├── utils/            # Funções auxiliares
│   ├── types/            # TypeScript types
│   ├── constants/        # Constantes
│   └── hooks/            # Custom hooks
├── server/               # Backend (tRPC)
│   ├── routers/          # tRPC routers
│   ├── services/         # Business logic
│   ├── db/               # Database client
│   └── middleware/       # tRPC middleware
├── integrations/         # Integrações externas
│   ├── gmail/            # Gmail API
│   ├── whatsapp/         # WhatsApp API
│   └── supabase/         # Supabase helpers
├── tests/                # Testes
│   ├── unit/             # Testes unitários
│   ├── integration/      # Testes de integração
│   └── e2e/              # Testes E2E
├── docs/                 # Documentação
│   ├── stories/          # Stories de desenvolvimento
│   ├── prd/              # Product Requirements
│   ├── architecture/     # Arquitetura do sistema
│   └── guides/           # Guias
└── .aios-core/           # AIOS Framework

```

## 🎨 Design System

O projeto utiliza Tailwind CSS com um design system customizado:

### Cores

- **Primary:** `#3B82F6` (Blue)
- **Success:** `#10B981` (Green)
- **Warning:** `#F59E0B` (Amber)
- **Error:** `#EF4444` (Red)
- **Neutral:** Gray scale (50-900)

### Tipografia

- **Font:** Inter (Google Fonts)
- **Tamanhos:** heading-xl, heading-lg, heading-md, body-lg, body-md, body-sm

## 🧪 Testes

### Testes Unitários (Vitest)

```bash
npm test
npm run test:coverage  # Com coverage report
```

### Testes E2E (Playwright)

```bash
npm run test:e2e
```

## 🚢 Deploy

O projeto está configurado para deploy automático na Vercel.

### Configuração de Produção

1. Conecte o repositório à Vercel
2. Configure as variáveis de ambiente (Supabase URLs e keys)
3. Deploy automático em cada push para `main`

## 📚 Documentação

- [Product Requirements Document](./docs/prd/)
- [Arquitetura do Sistema](./docs/architecture/)
- [Stories de Desenvolvimento](./docs/stories/)
- [Guia de Contribuição](./CONTRIBUTING.md)

## 🤝 Contribuindo

Consulte [CONTRIBUTING.md](./CONTRIBUTING.md) para detalhes sobre nosso processo de desenvolvimento.

## 📄 Licença

Este projeto é privado e proprietário.

---

**Desenvolvido com AIOS Framework v2.2.0**

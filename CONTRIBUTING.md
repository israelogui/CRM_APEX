# Guia de Contribuição - CRM APEX

Obrigado pelo interesse em contribuir para o CRM APEX! Este documento descreve nosso processo de desenvolvimento e boas práticas.

## 📚 Metodologia de Desenvolvimento

Este projeto segue a metodologia **Story-Driven Development** utilizando o **AIOS Framework v2.2.0**.

### Conceitos Principais

- **Stories:** Unidades de trabalho que descrevem features ou melhorias
- **Tasks:** Passos específicos dentro de uma story
- **Acceptance Criteria (AC):** Critérios mensuráveis de completude
- **Dev Notes:** Contexto técnico e decisões arquiteturais

## 🔄 Workflow de Desenvolvimento

### 1. Seleção de Story

1. Consulte `docs/stories/` para stories disponíveis
2. Escolha uma story não iniciada ou em progresso
3. Leia completamente a story antes de começar

### 2. Implementação

#### 2.1 Configuração

```bash
# Clone o repositório
git clone <repository-url>
cd crm-apex

# Instale dependências
npm install

# Configure .env.local (veja README.md)
cp .env.example .env.local
```

#### 2.2 Criação de Branch

```bash
# Pattern: story-{id}-{short-description}
git checkout -b story-1.2-authentication
```

#### 2.3 Desenvolvimento

1. **Leia a Story Completa:** Entenda todos os ACs e Dev Notes
2. **Execute Tasks Sequencialmente:** Marque checkboxes conforme completa
3. **Siga os Padrões de Código:** Veja seção "Padrões de Código"
4. **Escreva Testes:** Teste cada funcionalidade implementada
5. **Atualize a Story:** Marque `[x]` em tasks completas

#### 2.4 Atualização da Story

Exemplo de marcação de progresso:

```markdown
## Tasks

### Task 1: Setup de Database

- [x] 1.1 Criar schema `users` no Supabase
- [x] 1.2 Configurar RLS policies
- [ ] 1.3 Criar migrations

### Task 2: Backend API

- [ ] 2.1 Criar tRPC router `auth`
- [ ] 2.2 Implementar mutation `signup`
```

### 3. Commits

#### 3.1 Convenções de Commit

Usamos **Conventional Commits**:

```bash
feat: add user authentication with Supabase Auth
fix: resolve infinite loop in useUser hook
docs: update README with environment variables
chore: configure Husky pre-commit hooks
test: add unit tests for auth router
refactor: extract validation logic to schemas
```

**Tipos de Commit:**

- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Apenas documentação
- `style`: Formatação de código (sem mudança de lógica)
- `refactor`: Refatoração sem mudar comportamento
- `test`: Adição ou correção de testes
- `chore`: Manutenção (deps, config, etc.)

#### 3.2 Mensagens de Commit

```bash
# Formato:
<type>: <description> [Story X.Y]

# Exemplo:
git commit -m "feat: implement login page with email/password [Story 1.2]"
```

### 4. Testes

#### 4.1 Antes de Commitar

```bash
# Executar todos os checks
npm run typecheck  # ✅ Verificar erros de tipo
npm run lint       # ✅ Verificar código style
npm test           # ✅ Executar testes unitários
```

#### 4.2 Escrever Testes

**Unit Tests (Vitest):**

```typescript
// tests/unit/lib/utils/formatCurrency.test.ts
import { describe, it, expect } from 'vitest';
import { formatCurrency } from '@/lib/utils/formatCurrency';

describe('formatCurrency', () => {
  it('should format BRL currency correctly', () => {
    expect(formatCurrency(1500.5)).toBe('R$ 1.500,50');
  });
});
```

**E2E Tests (Playwright):**

```typescript
// tests/e2e/auth/login.spec.ts
import { test, expect } from '@playwright/test';

test('should login with valid credentials', async ({ page }) => {
  await page.goto('/login');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');

  await expect(page).toHaveURL('/dashboard');
});
```

### 5. Pull Request

#### 5.1 Antes de Criar PR

```bash
# 1. Executar build de produção
npm run build

# 2. Executar todos os testes
npm test
npm run test:e2e

# 3. Verificar coverage (opcional)
npm run test:coverage
```

#### 5.2 Template de PR

```markdown
## Story

- **Story ID:** 1.2
- **Título:** Sistema de Autenticação com Supabase Auth
- **Link:** [docs/stories/1.2-authentication.md](./docs/stories/1.2-authentication.md)

## Resumo

Implementação completa do sistema de autenticação incluindo:

- Login com email/senha
- Google SSO
- Registro de novos usuários
- Middleware de proteção de rotas

## Acceptance Criteria

- [x] AC1: Página de login (/login) com email + senha funcional
- [x] AC2: Página de registro (/signup) para novos usuários
- [x] AC3: Google SSO configurado e funcional
- [x] AC4: Sessão persistente via JWT
- [x] AC5: Middleware de proteção de rotas
- [x] AC6: Logout funcional com limpeza de sessão
- [x] AC7: Tratamento de erros

## Testes

- [x] Unit tests com coverage > 70%
- [x] E2E tests para fluxo de login
- [x] Build de produção sem erros
- [x] Typecheck sem erros
- [x] Lint sem erros

## Screenshots (se aplicável)

[Adicionar screenshots de UI]

## Checklist

- [x] Código segue padrões do projeto
- [x] Testes adicionados/atualizados
- [x] Documentação atualizada
- [x] Story file atualizada com checkboxes
- [x] Sem console.logs desnecessários
- [x] Build de produção funciona
```

#### 5.3 Revisão

1. **Self-Review:** Revise seu próprio código antes de solicitar review
2. **Aguarde Aprovação:** Pelo menos 1 aprovação necessária
3. **Corrija Feedback:** Aplique sugestões da review
4. **Merge:** Após aprovação, faça merge para `main`

## 🎨 Padrões de Código

### TypeScript

```typescript
// ✅ BOM: Tipagem explícita
interface User {
  id: string;
  name: string;
  email: string;
}

function getUser(id: string): Promise<User> {
  return supabase.from('users').select().eq('id', id).single();
}

// ❌ EVITE: any
function getUser(id: any): any {
  // ...
}
```

### React Components

```typescript
// ✅ BOM: Client Component com tipagem
'use client';

import { FC } from 'react';

interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
}

export const Button: FC<ButtonProps> = ({
  label,
  onClick,
  variant = 'primary'
}) => {
  return (
    <button
      onClick={onClick}
      className={`btn btn-${variant}`}
    >
      {label}
    </button>
  );
};

// ❌ EVITE: Props sem tipagem
export const Button = ({ label, onClick }) => {
  // ...
};
```

### File Organization

```
feature/
├── index.ts                 # Barrel export
├── FeatureComponent.tsx     # Main component
├── FeatureForm.tsx          # Sub-component
├── useFeature.ts            # Custom hook
├── feature.schema.ts        # Zod schema
├── feature.types.ts         # TypeScript types
└── __tests__/
    └── FeatureComponent.test.tsx
```

### Naming Conventions

- **Components:** PascalCase (`UserProfile.tsx`)
- **Hooks:** camelCase com prefixo `use` (`useAuth.ts`)
- **Utils:** camelCase (`formatCurrency.ts`)
- **Constants:** UPPER_SNAKE_CASE (`API_BASE_URL`)
- **Types/Interfaces:** PascalCase (`User`, `AuthResponse`)
- **Files:** kebab-case para outros (`user-profile-card.tsx`)

### Import Order

```typescript
// 1. React imports
import { useState, useEffect } from 'react';

// 2. External libs
import { z } from 'zod';
import { useQuery } from '@tanstack/react-query';

// 3. Internal absolute imports (@/)
import { Button } from '@/components/ui/Button';
import { useAuth } from '@/lib/hooks/useAuth';

// 4. Relative imports
import { UserCard } from './UserCard';
import { formatUserName } from './utils';
```

### Error Handling

```typescript
// ✅ BOM: Try-catch com logging
try {
  const user = await createUser(data);
  return { success: true, user };
} catch (error) {
  console.error('Error creating user:', error);
  throw new Error(`Failed to create user: ${error.message}`);
}

// ✅ BOM: tRPC error handling
import { TRPCError } from '@trpc/server';

throw new TRPCError({
  code: 'NOT_FOUND',
  message: 'User not found',
});
```

## 🧪 Testes

### Coverage Mínimo

- **Unit Tests:** > 70% coverage
- **E2E Tests:** Fluxos críticos (login, criação de lead, conversão)

### Quando Testar

- ✅ Lógica de negócio (utils, services)
- ✅ Componentes complexos com state
- ✅ Custom hooks
- ✅ tRPC routers
- ✅ Fluxos críticos de usuário (E2E)

### Quando NÃO Testar (excessivamente)

- ❌ Componentes UI simples (Button, Input) - teste via E2E
- ❌ Configurações estáticas
- ❌ Types/Interfaces

## 🚫 Code Smells a Evitar

### 1. Código Duplicado

```typescript
// ❌ EVITE
function formatUserName(user) {
  return `${user.firstName} ${user.lastName}`;
}

function formatAuthorName(author) {
  return `${author.firstName} ${author.lastName}`;
}

// ✅ REFATORE
function formatFullName(person: { firstName: string; lastName: string }) {
  return `${person.firstName} ${person.lastName}`;
}
```

### 2. Funções Muito Longas

```typescript
// ❌ EVITE: Função com > 50 linhas
function processUserData(user) {
  // 100+ linhas de código
}

// ✅ REFATORE: Extraia funções menores
function processUserData(user: User) {
  const validated = validateUser(user);
  const normalized = normalizeUserData(validated);
  const enriched = enrichUserProfile(normalized);
  return enriched;
}
```

### 3. Magic Numbers/Strings

```typescript
// ❌ EVITE
if (user.role === 'admin') {
  /* ... */
}
setTimeout(callback, 30000);

// ✅ USE CONSTANTES
const USER_ROLES = {
  ADMIN: 'admin',
  MANAGER: 'manager',
  VENDOR: 'vendor',
} as const;

const TIMEOUTS = {
  API_TIMEOUT: 30_000, // 30 seconds
} as const;

if (user.role === USER_ROLES.ADMIN) {
  /* ... */
}
setTimeout(callback, TIMEOUTS.API_TIMEOUT);
```

## 📦 Dependências

### Adicionar Nova Dependência

1. **Avalie a necessidade:** Justifique por que a lib é necessária
2. **Verifique bundle size:** Use [bundlephobia.com](https://bundlephobia.com)
3. **Verifique manutenção:** Última release, issues abertas, downloads/semana
4. **Documente:** Adicione comentário no PR explicando a escolha

```bash
# Produção
npm install <package>

# Desenvolvimento
npm install --save-dev <package>
```

## 🆘 Ajuda e Suporte

### Problemas Comuns

**Build Errors:**

```bash
# Limpar cache
rm -rf .next node_modules
npm install
npm run build
```

**TypeScript Errors:**

```bash
# Reiniciar TypeScript server no VS Code
Ctrl+Shift+P > TypeScript: Restart TS Server
```

**Test Failures:**

```bash
# Executar teste específico
npm test -- path/to/test.test.ts

# Modo watch
npm test -- --watch
```

### Recursos

- **AIOS Framework:** `.aios-core/` (agents, tasks, workflows)
- **Stories:** `docs/stories/`
- **Arquitetura:** `docs/architecture/`
- **PRD:** `docs/prd/`

## 📞 Contato

Para dúvidas ou sugestões, abra uma issue no repositório.

---

**Desenvolvido com AIOS Framework v2.2.0**

# ADR-005: Feature-Sliced Design e shadcn/ui

## Status

- Status: ✅ Aceito
- Decidido em: 2025-09-24
- Decidido por: Equipe de Desenvolvimento

## Contexto

Para o desenvolvimento do frontend da área administrativa de Bits, precisávamos definir uma arquitetura de organização de código que atendesse aos seguintes requisitos:

- **Escalabilidade**: Suporte ao crescimento da aplicação com múltiplas features
- **Manutenibilidade**: Código organizado e fácil de manter por equipes
- **Reutilização**: Componentes e lógicas reutilizáveis entre features
- **Isolamento**: Features independentes que não se acoplam desnecessariamente
- **Testabilidade**: Estrutura que facilite testes unitários e de integração
- **Onboarding**: Arquitetura clara para novos desenvolvedores

Além disso, para UI/UX, precisávamos de:

- **Consistência**: Design system unificado
- **Performance**: Componentes otimizados
- **Acessibilidade**: Compliance com padrões WCAG
- **Flexibilidade**: Customização sem perder consistência
- **Futuro**: Preparação para design system próprio

## Decisão

**Adotamos Feature-Sliced Design (FSD) como arquitetura frontend** combinado com **shadcn/ui como sistema de componentes**.

### Feature-Sliced Design (FSD)

Organizaremos o código frontend em camadas bem definidas:

```
src/
├── app/              # App layer - configuração global
├── pages/            # Pages layer - rotas da aplicação
├── widgets/          # Widgets layer - componentes de negócio complexos
├── features/         # Features layer - funcionalidades isoladas
├── entities/         # Entities layer - modelos de domínio
└── shared/           # Shared layer - UI kit e utilitários
```

### shadcn/ui como UI Framework

Utilizaremos shadcn/ui como base para componentes UI, que oferece:

- Componentes baseados em Radix UI (acessibilidade)
- Styled com Tailwind CSS
- Copy-paste approach (não dependência externa)
- Altamente customizável

## Alternativas Consideradas

### Arquitetura de Código

#### Feature-by-Type (tradicional)

**Rejeitada por:**

- Baixa coesão entre arquivos relacionados
- Dificuldade para encontrar código relacionado a uma feature
- Coupling implícito entre features

#### Atomic Design

**Rejeitada por:**

- Foco apenas em componentes UI
- Não resolve organização de lógica de negócio
- Hierarquia rígida demais

#### Domain-Driven Design Frontend

**Rejeitada por:**

- Complexidade desnecessária para o escopo
- Over-engineering para uma aplicação admin
- Curva de aprendizado alta

### UI Framework

#### Vuetify

**Rejeitada por:**

- Design Material muito específico
- Dificuldade de customização profunda
- Bundle size maior
- Acoplamento forte com framework

#### PrimeVue

**Rejeitada por:**

- Menos flexibilidade de customização
- Community menor
- Design menos moderno por padrão

#### CSS/SCSS puro

**Rejeitada por:**

- Manutenção complexa
- Inconsistências de design
- Produtividade baixa

#### Styled Components / CSS-in-JS

**Rejeitada por:**

- Runtime overhead
- Debugging mais complexo
- Não alinha com Tailwind CSS

## Consequências

### Positivas

#### Feature-Sliced Design

- **Escalabilidade**: Cada feature é isolada e pode crescer independentemente
- **Manutenibilidade**: Código relacionado agrupado, fácil de encontrar
- **Testabilidade**: Testes focados por feature, isolação clara
- **Team Productivity**: Múltiplas pessoas podem trabalhar em features diferentes
- **Reusabilidade**: Shared layer promove reutilização

#### shadcn/ui

- **Flexibilidade**: Componentes copiáveis e customizáveis
- **Performance**: Sem runtime overhead, tree-shaking otimizado
- **Consistência**: Design system baseado em tokens
- **Acessibilidade**: Radix UI garante a11y compliance
- **Future-proof**: Base sólida para design system próprio

### Negativas

#### Feature-Sliced Design

- **Learning Curve**: Time precisa aprender nova arquitetura
- **Initial Overhead**: Setup inicial mais complexo
- **Discipline Required**: Requer disciplina para manter separação

#### shadcn/ui

- **Manual Updates**: Componentes são copiados, não dependência
- **Initial Setup**: Configuração inicial de Tailwind e tokens
- **Limited Components**: Menos componentes que libraries completas

### Neutras

#### Migration Strategy

- **Incremental**: Podemos migrar componentes gradualmente
- **Coexistence**: Pode coexistir temporariamente com outros padrões

#### Design System Evolution

- **Foundation**: shadcn/ui serve como base para design system próprio
- **Token System**: Tailwind config pode evoluir para design tokens

## Notas de Implementação

### Estrutura FSD Detalhada

```typescript
// src/app/
app/
├── providers/        # Context providers (Auth, Theme, etc.)
├── store/           # Global Pinia store
├── router/          # Vue Router configuration
└── styles/          # Global styles e Tailwind config

// src/pages/
pages/
├── dashboard/       # Dashboard page
├── employees/       # Employees listing page
├── bits/           # Bits management pages
└── reports/        # Reports pages

// src/widgets/
widgets/
├── employee-card/   # Complex employee card widget
├── bits-summary/    # Bits summary widget
└── navigation/      # Navigation widget

// src/features/
features/
├── assign-bits/     # Bit assignment feature
├── employee-search/ # Employee search feature
├── generate-report/ # Report generation feature
└── auth/           # Authentication feature

// src/entities/
entities/
├── employee/        # Employee model e API
├── bits/           # Bits model e API
├── report/         # Report model e API
└── user/           # User model e API

// src/shared/
shared/
├── ui/             # shadcn/ui components
├── lib/            # Utility functions
├── api/            # HTTP client configuration
├── types/          # TypeScript types
└── constants/      # App constants
```

### shadcn/ui Setup

```json
// package.json dependencies
{
  "@radix-ui/react-*": "latest",
  "tailwindcss": "latest",
  "class-variance-authority": "latest",
  "clsx": "latest",
  "tailwind-merge": "latest"
}
```

```typescript
// src/shared/ui/button/Button.vue
<script setup lang="ts">
import { computed } from 'vue'
import { cn } from '@/shared/lib/utils'

interface ButtonProps {
  variant?: 'default' | 'destructive' | 'outline' | 'secondary' | 'ghost' | 'link'
  size?: 'default' | 'sm' | 'lg' | 'icon'
}

const props = withDefaults(defineProps<ButtonProps>(), {
  variant: 'default',
  size: 'default'
})

const buttonClass = computed(() =>
  cn(
    'inline-flex items-center justify-center rounded-md text-sm font-medium',
    'ring-offset-background transition-colors',
    'focus-visible:outline-none focus-visible:ring-2',
    'disabled:pointer-events-none disabled:opacity-50',
    {
      'bg-primary text-primary-foreground hover:bg-primary/90': props.variant === 'default',
      'bg-destructive text-destructive-foreground hover:bg-destructive/90': props.variant === 'destructive',
      // ... other variants
    },
    {
      'h-10 px-4 py-2': props.size === 'default',
      'h-9 rounded-md px-3': props.size === 'sm',
      // ... other sizes
    }
  )
)
</script>

<template>
  <button :class="buttonClass">
    <slot />
  </button>
</template>
```

### Import Rules (FSD)

```typescript
// ✅ Allowed imports (bottom-up)
// shared can import: nothing
// entities can import: shared
// features can import: shared, entities
// widgets can import: shared, entities, features
// pages can import: shared, entities, features, widgets
// app can import: shared, entities, features, widgets, pages

// ❌ Forbidden imports
// features can't import other features
// entities can't import features
// upward imports are forbidden
```

### Tailwind Configuration

```javascript
// tailwind.config.js
module.exports = {
  content: ["./src/**/*.{vue,js,ts}"],
  theme: {
    extend: {
      colors: {
        // Design tokens for future design system
        primary: {
          50: "#f0f9ff",
          500: "#3b82f6",
          900: "#1e3a8a",
        },
        // ... other tokens
      },
    },
  },
  plugins: [require("@tailwindcss/forms")],
};
```

### ESLint Rules for FSD

```javascript
// .eslintrc.js
module.exports = {
  rules: {
    "import/no-restricted-paths": [
      "error",
      {
        zones: [
          {
            target: "./src/shared",
            from: [
              "./src/entities",
              "./src/features",
              "./src/widgets",
              "./src/pages",
              "./src/app",
            ],
          },
          {
            target: "./src/entities",
            from: [
              "./src/features",
              "./src/widgets",
              "./src/pages",
              "./src/app",
            ],
          },
          {
            target: "./src/features",
            from: ["./src/widgets", "./src/pages", "./src/app"],
          },
          // ... other zones
        ],
      },
    ],
  },
};
```

## Links Relacionados

- [Feature-Sliced Design Documentation](https://feature-sliced.design/)
- [shadcn/ui Documentation](https://ui.shadcn.com/)
- [Tailwind CSS Documentation](https://tailwindcss.com/)
- [Radix UI Documentation](https://www.radix-ui.com/)
- [ADR-001: Frontend Framework](./001-frontend-framework.md)

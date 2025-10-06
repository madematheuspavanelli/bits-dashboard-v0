# Guia de Desenvolvimento - Bits Área Administrativa

Este guia contém todas as informações necessárias para desenvolvedores contribuírem com o projeto Bits Admin.

## Índice

- [Setup do Projeto](#setup-do-projeto)
- [Arquitetura de Desenvolvimento](#arquitetura-de-desenvolvimento)
- [Convenções e Padrões](#convenções-e-padrões)
- [Workflow de Desenvolvimento](#workflow-de-desenvolvimento)
- [Testes](#testes)
- [Build e Deploy](#build-e-deploy)
- [Troubleshooting](#troubleshooting)

## Setup do Projeto

### Pré-requisitos

- **Node.js**: v22+ LTS (obrigatório versão 22 ou superior)
- **pnpm**: v8+ (gerenciador de pacotes obrigatório)
- **Git**: v2.30+
- **IDE**: VS Code (extensões recomendadas no `.vscode/extensions.json`)
- **Browser moderno**: Chrome/Edge/Firefox para desenvolvimento

### Instalação

```bash
# 1. Clonar repositório
git clone https://github.com/company/bits-admin.git
cd bits-admin

# 2. Instalar dependências
pnpm install

# 3. Configurar environment
cp .env.example .env.local
# Editar .env.local com URLs das APIs externas

# 4. Iniciar modo desenvolvimento (com API mocks)
pnpm dev

# 5. Para usar APIs reais (opcional)
pnpm dev:api-real
```

### Estrutura do Projeto

```
bits-admin/
├── .github/              # GitHub Actions workflows
├── .vscode/              # VS Code configurações
├── public/               # Assets estáticos
├── src/                  # Código fonte Vue 3 + Feature-Sliced Design
│   ├── app/              # App layer - configuração global
│   │   ├── providers/    # Vue providers/plugins
│   │   ├── store/        # Pinia store global
│   │   ├── router/       # Vue Router configuração
│   │   └── main.ts       # Entry point da aplicação
│   ├── pages/            # Pages layer - componentes de rota
│   │   ├── dashboard/    # /dashboard
│   │   ├── employees/    # /employees
│   │   └── bits/         # /bits
│   ├── widgets/          # Widgets layer - componentes complexos
│   │   ├── employee-card/     # Widget de colaborador
│   │   ├── bits-summary/      # Widget resumo bits
│   │   └── navigation/        # Widget navegação
│   ├── features/         # Features layer - funcionalidades isoladas
│   │   ├── assign-bits/       # Feature atribuir bits
│   │   ├── employee-search/   # Feature buscar colaborador
│   │   └── auth/             # Feature autenticação
│   ├── entities/         # Entities layer - modelos de domínio
│   │   ├── employee/     # Employee entity
│   │   ├── bits/         # Bits entity
│   │   └── user/         # User entity
│   └── shared/           # Shared layer - recursos compartilhados
│       ├── ui/           # shadcn/ui components
│       ├── lib/          # Utilities
│       ├── api/          # HTTP client + TanStack Query
│       ├── composables/  # Vue composables
│       ├── types/        # TypeScript types
│       └── constants/    # Constantes da aplicação
├── docs/                 # Documentação
├── vite.config.ts        # Configuração Vite
├── package.json          # Dependencies e scripts
└── tsconfig.json         # TypeScript config
```

## Arquitetura de Desenvolvimento

### Stack Principal

- **Frontend**: Vue 3 + TypeScript + Vite + Feature-Sliced Design
- **UI Framework**: shadcn/ui + Tailwind CSS v4 (CSS-based config)
- **Roteamento**: Vue Router 4
- **Estado Global**: Pinia
- **Estado Servidor**: TanStack Query (Vue Query)
- **Tabelas**: TanStack Table + shadcn/ui
- **APIs**: Consumo de APIs externas existentes (fetch/axios)
- **Mock/Dev**: MSW (Mock Service Worker)
- **Testing**: Vitest + Playwright
- **Build Tool**: Vite

#### Tailwind CSS v4 Setup

O projeto usa Tailwind CSS v4 com configuração CSS-first:

```css
/* src/app.css */
@import "tailwindcss";

@theme {
  --color-primary: hsl(var(--primary));
  --color-secondary: hsl(var(--secondary));
  /* ... outras cores do design system */
}

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    /* ... valores das CSS variables */
  }
}
```

**Principais mudanças da v4:**

- ✅ Sem `postcss.config.js` ou `tailwind.config.js`
- ✅ Configuração via CSS com `@theme`
- ✅ CSS variables nativo para design tokens
- ✅ Compatibilidade total com shadcn/ui

### Padrões Arquiteturais

#### Frontend (Vue 3 + Feature-Sliced Design)

```
App Layer (Vue App + Router + Pinia + Global Plugins)
    ↓
Pages Layer (Route Components with Vue Router)
    ↓
Widgets Layer (Complex Business Components)
    ↓
Features Layer (Business Logic + TanStack Query)
    ↓
Entities Layer (Domain Models + API Types)
    ↓
Shared Layer (UI Kit + Utils + HTTP Client)
```

#### API Integration

```
TanStack Query (Cache + Sync)
    ↓
Axios/Fetch (HTTP Client)
    ↓
External APIs (Bits, Auth, HR)
    ↓
MSW (Development Mocks)
```

## Convenções e Padrões

### Git Workflow

- **Branch Strategy**: GitFlow modificado
  - `main`: Produção (protected)
  - `develop`: Development (protected)
  - `feature/*`: Novas funcionalidades
  - `bugfix/*`: Correções de bugs
  - `hotfix/*`: Correções urgentes para produção

### Commits (Conventional Commits)

```bash
# Formato
<type>(<scope>): <description>

# Tipos
feat:     Nova funcionalidade
fix:      Correção de bug
docs:     Documentação
style:    Formatação, lint fixes
refactor: Refatoração de código
test:     Adição/modificação de testes
chore:    Tarefas de manutenção

# Exemplos
feat(auth): implementar autenticação SAML
fix(reports): corrigir geração de PDF
docs(api): atualizar documentação OpenAPI
test(bits): adicionar testes para atribuição
```

### Naming Conventions

#### Arquivos e Pastas (kebab-case)

```bash
# Componentes Vue (kebab-case)
user-profile.vue
bits-attribution-form.vue
employee-table.vue

# Arquivos TypeScript (kebab-case)
use-auth.ts
use-bits-history.ts
auth-store.ts
employee-store.ts

# Pastas (kebab-case)
assign-bits/
employee-search/
bits-summary/

# Assets (kebab-case)
company-logo.svg
user-avatar.png
```

#### Código JavaScript/TypeScript

```typescript
// Componentes em template (PascalCase)
<UserProfile />
<BitsAttributionForm />

// Composables (camelCase com 'use' prefix)
const { user, login } = useAuth()
const { history } = useBitsHistory()

// Stores (camelCase)
const authStore = useAuthStore()
const employeeStore = useEmployeeStore()

// Types e Interfaces (PascalCase)
interface User {}
type ApiResponse<T> = {}

// Constants (SCREAMING_SNAKE_CASE)
const API_ENDPOINTS = {}
const USER_ROLES = {}

// Environment variables (SCREAMING_SNAKE_CASE)
VITE_API_BASE_URL
VITE_AUTH_PROVIDER_URL
```

### Code Style

#### TypeScript + Vue 3

```json
// eslint.config.js
{
  "extends": ["@vue/typescript/recommended", "prettier"],
  "rules": {
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/explicit-function-return-type": "warn",
    "vue/component-name-in-template-casing": ["error", "PascalCase"],
    "vue/multi-word-component-names": "error",
    "vue/component-definition-name-casing": ["error", "PascalCase"],
    "unicorn/filename-case": [
      "error",
      {
        "case": "kebabCase",
        "ignore": ["README.md", "LICENSE", "CHANGELOG.md"]
      }
    ]
  }
}
```

#### Formatação (Prettier)

```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "es5",
  "tabWidth": 2,
  "printWidth": 100
}
```

### Component Patterns

#### Feature-Sliced Design Structure

```
src/
├── app/                    # Configuração global
│   ├── providers/          # Context providers
│   ├── store/             # Global store
│   └── router/            # Router config
├── pages/                 # Páginas (rotas)
│   ├── dashboard/         # /dashboard
│   ├── employees/         # /employees
│   └── bits/             # /bits
├── widgets/               # Componentes complexos
│   ├── employee-card/     # Widget de colaborador
│   ├── bits-summary/      # Widget resumo bits
│   └── navigation/        # Widget navegação
├── features/              # Funcionalidades isoladas
│   ├── assign-bits/       # Feature atribuir bits
│   ├── employee-search/   # Feature buscar colaborador
│   └── auth/             # Feature autenticação
├── entities/              # Modelos de domínio
│   ├── employee/          # Employee entity
│   ├── bits/             # Bits entity
│   └── user/             # User entity
└── shared/               # Recursos compartilhados
    ├── ui/               # shadcn/ui components
    ├── lib/              # Utilities
    ├── api/              # HTTP client + TanStack Query
    ├── composables/      # Vue composables
    └── types/            # TypeScript types
```

### Padrões de Código

#### TanStack Query + API Integration

```typescript
// shared/api/employees.ts
import { useQuery, useMutation, useQueryClient } from "@tanstack/vue-query";
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
});

export function useEmployees() {
  return useQuery({
    queryKey: ["employees"],
    queryFn: () => api.get<Employee[]>("/employees").then((res) => res.data),
    staleTime: 5 * 60 * 1000, // 5 minutos
  });
}

export function useAssignBits() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data: AssignBitsRequest) =>
      api.post("/bits/assign", data).then((res) => res.data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["employees"] });
      queryClient.invalidateQueries({ queryKey: ["bits-history"] });
    },
  });
}

// features/employee-list/composables/useEmployeeFilters.ts
export function useEmployeeFilters() {
  const searchTerm = ref("");
  const department = ref("");

  const { data: employees, isLoading } = useEmployees();

  const filteredEmployees = computed(
    () =>
      employees.value?.filter(
        (emp) =>
          emp.name.toLowerCase().includes(searchTerm.value.toLowerCase()) &&
          (department.value === "" || emp.department === department.value)
      ) || []
  );

  return { filteredEmployees, isLoading, searchTerm, department };
}
```

#### TanStack Table + shadcn/ui

```vue
<!-- widgets/employee-table/employee-table.vue -->
<template>
  <div class="space-y-4">
    <!-- Toolbar com filtros -->
    <div class="flex items-center justify-between">
      <Input
        v-model="globalFilter"
        placeholder="Buscar colaboradores..."
        class="max-w-sm"
      />
      <Select v-model="departmentFilter">
        <SelectTrigger class="w-[200px]">
          <SelectValue placeholder="Departamento" />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="">Todos</SelectItem>
          <SelectItem value="tech">Tecnologia</SelectItem>
          <SelectItem value="hr">RH</SelectItem>
        </SelectContent>
      </Select>
    </div>

    <!-- Tabela -->
    <div class="rounded-md border">
      <Table>
        <TableHeader>
          <TableRow
            v-for="headerGroup in table.getHeaderGroups()"
            :key="headerGroup.id"
          >
            <TableHead
              v-for="header in headerGroup.headers"
              :key="header.id"
              @click="header.column.getToggleSortingHandler()?.($event)"
              :class="[
                'cursor-pointer select-none',
                header.column.getCanSort() && 'hover:bg-muted/50',
              ]"
            >
              <div class="flex items-center space-x-2">
                <FlexRender
                  :render="header.column.columnDef.header"
                  :props="header.getContext()"
                />
                <component
                  :is="getSortIcon(header.column.getIsSorted())"
                  class="h-4 w-4"
                />
              </div>
            </TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow
            v-for="row in table.getRowModel().rows"
            :key="row.id"
            :data-state="row.getIsSelected() && 'selected'"
          >
            <TableCell v-for="cell in row.getVisibleCells()" :key="cell.id">
              <FlexRender
                :render="cell.column.columnDef.cell"
                :props="cell.getContext()"
              />
            </TableCell>
          </TableRow>
        </TableBody>
      </Table>
    </div>

    <!-- Paginação -->
    <div class="flex items-center justify-between px-2">
      <div class="text-sm text-muted-foreground">
        {{ table.getFilteredSelectedRowModel().rows.length }} de
        {{ table.getFilteredRowModel().rows.length }} selecionados
      </div>
      <div class="flex items-center space-x-6">
        <div class="flex items-center space-x-2">
          <p class="text-sm font-medium">Linhas por página</p>
          <Select
            :model-value="table.getState().pagination.pageSize.toString()"
            @update:model-value="table.setPageSize(Number($event))"
          >
            <SelectTrigger class="h-8 w-[70px]">
              <SelectValue />
            </SelectTrigger>
            <SelectContent side="top">
              <SelectItem value="10">10</SelectItem>
              <SelectItem value="20">20</SelectItem>
              <SelectItem value="50">50</SelectItem>
            </SelectContent>
          </Select>
        </div>
        <div class="flex items-center space-x-2">
          <Button
            variant="outline"
            size="sm"
            @click="table.previousPage()"
            :disabled="!table.getCanPreviousPage()"
          >
            Anterior
          </Button>
          <Button
            variant="outline"
            size="sm"
            @click="table.nextPage()"
            :disabled="!table.getCanNextPage()"
          >
            Próximo
          </Button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import {
  createColumnHelper,
  getCoreRowModel,
  getFilteredRowModel,
  getPaginationRowModel,
  getSortedRowModel,
  useVueTable,
  type ColumnFiltersState,
  type SortingState,
} from "@tanstack/vue-table";
import { FlexRender } from "@tanstack/vue-table";
import { ArrowUpDown, ArrowUp, ArrowDown } from "lucide-vue-next";

interface Employee {
  id: string;
  name: string;
  email: string;
  department: string;
  bitsTotal: number;
  manager: string;
}

const props = defineProps<{
  employees: Employee[];
}>();

// Estado da tabela
const sorting = ref<SortingState>([]);
const columnFilters = ref<ColumnFiltersState>([]);
const globalFilter = ref("");
const departmentFilter = ref("");

// Column helper para type safety
const columnHelper = createColumnHelper<Employee>();

// Definição das colunas
const columns = [
  columnHelper.accessor("name", {
    header: "Nome",
    cell: (info) => info.getValue(),
  }),
  columnHelper.accessor("email", {
    header: "Email",
    cell: (info) => info.getValue(),
  }),
  columnHelper.accessor("department", {
    header: "Departamento",
    cell: (info) => info.getValue(),
  }),
  columnHelper.accessor("bitsTotal", {
    header: "Total de Bits",
    cell: (info) => info.getValue().toLocaleString(),
  }),
  columnHelper.display({
    id: "actions",
    header: "Ações",
    cell: ({ row }) => h(EmployeeActions, { employee: row.original }),
  }),
];

// Configuração da tabela
const table = useVueTable({
  get data() {
    return props.employees;
  },
  columns,
  getCoreRowModel: getCoreRowModel(),
  getPaginationRowModel: getPaginationRowModel(),
  getSortedRowModel: getSortedRowModel(),
  getFilteredRowModel: getFilteredRowModel(),
  onSortingChange: (updaterOrValue) => {
    sorting.value =
      typeof updaterOrValue === "function"
        ? updaterOrValue(sorting.value)
        : updaterOrValue;
  },
  onColumnFiltersChange: (updaterOrValue) => {
    columnFilters.value =
      typeof updaterOrValue === "function"
        ? updaterOrValue(columnFilters.value)
        : updaterOrValue;
  },
  onGlobalFilterChange: (updaterOrValue) => {
    globalFilter.value =
      typeof updaterOrValue === "function"
        ? updaterOrValue(globalFilter.value)
        : updaterOrValue;
  },
  state: {
    get sorting() {
      return sorting.value;
    },
    get columnFilters() {
      return columnFilters.value;
    },
    get globalFilter() {
      return globalFilter.value;
    },
  },
});

// Ícones de ordenação
const getSortIcon = (sorted: false | "asc" | "desc") => {
  if (sorted === "asc") return ArrowUp;
  if (sorted === "desc") return ArrowDown;
  return ArrowUpDown;
};

// Watch para filtro de departamento
watch(departmentFilter, (newValue) => {
  table.getColumn("department")?.setFilterValue(newValue);
});
</script>
```

```vue
<template>
  <div class="space-y-6">
    <Card>
      <CardHeader>
        <CardTitle>Atribuir Bits</CardTitle>
        <CardDescription>
          Atribua bits para reconhecer o desempenho do colaborador
        </CardDescription>
      </CardHeader>
      <CardContent class="space-y-4">
        <div class="space-y-2">
          <Label for="amount">Quantidade de Bits</Label>
          <Input
            id="amount"
            v-model.number="bitsAmount"
            type="number"
            placeholder="Digite a quantidade"
            :min="1"
            :max="maxBits"
          />
        </div>

        <div class="space-y-2">
          <Label for="reason">Motivo</Label>
          <Textarea
            id="reason"
            v-model="reason"
            placeholder="Descreva o motivo da premiação"
            :min-length="10"
          />
        </div>
      </CardContent>
      <CardFooter class="flex justify-between">
        <Button variant="outline" @click="$emit('cancel')"> Cancelar </Button>
        <Button
          :disabled="!isValidAmount || reason.length < 10"
          @click="handleSubmit"
        >
          Atribuir Bits
        </Button>
      </CardFooter>
    </Card>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/shared/ui/card";
import { Button } from "@/shared/ui/button";
import { Input } from "@/shared/ui/input";
import { Label } from "@/shared/ui/label";
import { Textarea } from "@/shared/ui/textarea";
import type { User, BitsTransaction } from "@/shared/types";

// Props e emits tipados
interface Props {
  user: User;
  maxBits?: number;
}

interface Emits {
  submit: [transaction: BitsTransaction];
  cancel: [];
}

const props = withDefaults(defineProps<Props>(), {
  maxBits: 1000,
});

const emits = defineEmits<Emits>();

// Estado local
const bitsAmount = ref(0);
const reason = ref("");

// Computed properties
const isValidAmount = computed(
  () => bitsAmount.value > 0 && bitsAmount.value <= props.maxBits
);

// Methods
const handleSubmit = () => {
  if (!isValidAmount.value || reason.value.length < 10) return;

  emits("submit", {
    userId: props.user.id,
    amount: bitsAmount.value,
    reason: reason.value,
  });
};
</script>
```

#### FSD Import Rules

```typescript
// ✅ Imports permitidos (bottom-up)
// shared → pode importar: nada
// entities → pode importar: shared
// features → pode importar: shared, entities
// widgets → pode importar: shared, entities, features
// pages → pode importar: shared, entities, features, widgets
// app → pode importar: todos

// ❌ Imports proibidos
// features não podem importar outras features
// entities não podem importar features
// imports "para cima" são proibidos

// Exemplo: feature/assign-bits
import { Button } from "@/shared/ui/button"; // ✅ OK
import { Employee } from "@/entities/employee"; // ✅ OK
import { SearchFeature } from "@/features/search"; // ❌ Erro!

// Exemplo: widget/employee-card
import { Button } from "@/shared/ui/button"; // ✅ OK
import { Employee } from "@/entities/employee"; // ✅ OK
import { AssignBits } from "@/features/assign-bits"; // ✅ OK
```

### API Patterns

#### HTTP Client Configuration

```typescript
// shared/api/client.ts
import axios from "axios";

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
  headers: {
    "Content-Type": "application/json",
  },
});

// Request interceptor para autenticação
apiClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem("auth_token");
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor para tratamento de erros
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Redirect para login
      window.location.href = "/login";
    }
    return Promise.reject(error);
  }
);

export { apiClient };
```

#### Error Handling Pattern

```typescript
// shared/composables/useApiError.ts
export function useApiError() {
  const handleApiError = (error: any) => {
    if (axios.isAxiosError(error)) {
      const message = error.response?.data?.message || error.message;
      const status = error.response?.status;

      // Log para monitoramento
      console.error("API Error:", { message, status, url: error.config?.url });

      return { message, status };
    }

    return { message: "Erro inesperado", status: 500 };
  };

  return { handleApiError };
}
```

## Workflow de Desenvolvimento

### 1. Criação de Feature

```bash
# 1. Criar branch da develop
git checkout develop
git pull origin develop
git checkout -b feature/bits-bulk-assignment

# 2. Desenvolver funcionalidade
# ... codificar ...

# 3. Testes locais
pnpm test
pnpm lint
pnpm type-check

# 4. Commit changes
git add .
git commit -m "feat(bits): implementar atribuição em lote"

# 5. Push e criar PR
git push origin feature/bits-bulk-assignment
# Criar PR no GitHub
```

### 2. Code Review

- **Automated Checks**: Tests, linting, type-checking
- **Manual Review**: Code quality, architecture, security
- **Approval**: Mínimo 2 aprovações (1 senior dev + 1 tech lead)

### 3. Deploy Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - run: pnpm install
      - run: pnpm test:ci
      - run: pnpm lint
      - run: pnpm type-check

  deploy-dev:
    if: github.ref == 'refs/heads/develop'
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Development
        run: |
          # Deploy steps for development

  deploy-prod:
    if: github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to Production
        run: |
          # Deploy steps for production
```

## Testes

### Estratégia de Testes

- **Unit Tests**: 80% coverage mínimo (Vitest)
- **Component Tests**: Componentes Vue isolados (Vitest + Testing Library)
- **E2E Tests**: Fluxos críticos de usuário (Playwright)
- **API Contract Tests**: Mocks/dublês das APIs externas (MSW)

### Frontend Unit Testing (Vitest + Testing Library)

```typescript
// features/assign-bits/components/AssignBitsForm.spec.ts
import { render, screen, fireEvent, waitFor } from "@testing-library/vue";
import { describe, it, expect, vi } from "vitest";
import { QueryClient, QueryClientProvider } from "@tanstack/vue-query";
import AssignBitsForm from "./assign-bits-form.vue";

const createWrapper = (props = {}) => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
  });

  return render(AssignBitsForm, {
    props: {
      user: { id: "123", name: "John Doe" },
      ...props,
    },
    global: {
      plugins: [[QueryClientProvider, { client: queryClient }]],
    },
  });
};

describe("AssignBitsForm", () => {
  it("should render form fields correctly", () => {
    createWrapper();

    expect(screen.getByLabelText("Quantidade de Bits")).toBeInTheDocument();
    expect(screen.getByLabelText("Motivo")).toBeInTheDocument();
    expect(screen.getByText("Atribuir Bits")).toBeInTheDocument();
  });

  it("should validate form fields", async () => {
    createWrapper({ maxBits: 500 });

    const amountInput = screen.getByLabelText("Quantidade de Bits");
    const reasonInput = screen.getByLabelText("Motivo");
    const submitButton = screen.getByText("Atribuir Bits");

    // Testar valores inválidos
    await fireEvent.update(amountInput, "1000"); // > maxBits
    await fireEvent.update(reasonInput, "Short"); // < 10 chars

    expect(submitButton).toBeDisabled();

    // Testar valores válidos
    await fireEvent.update(amountInput, "100");
    await fireEvent.update(reasonInput, "Excelente desempenho no projeto");

    expect(submitButton).not.toBeDisabled();
  });

  it("should handle loading and error states", async () => {
    // Mock da API com erro
    vi.mock("@/shared/api/bits", () => ({
      useAssignBits: () => ({
        mutateAsync: vi.fn().mockRejectedValue(new Error("Network error")),
        isPending: { value: false },
        error: { value: null },
        reset: vi.fn(),
      }),
    }));

    createWrapper();

    const amountInput = screen.getByLabelText("Quantidade de Bits");
    const reasonInput = screen.getByLabelText("Motivo");
    const submitButton = screen.getByText("Atribuir Bits");

    await fireEvent.update(amountInput, "100");
    await fireEvent.update(reasonInput, "Valid reason for testing");
    await fireEvent.click(submitButton);

    await waitFor(() => {
      expect(screen.getByText("Network error")).toBeInTheDocument();
    });
  });
});
```

### E2E Testing (Playwright)

```typescript
// e2e/assign-bits.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Atribuição de Bits", () => {
  test.beforeEach(async ({ page }) => {
    // Login como gestor
    await page.goto("/login");
    await page.fill('[data-testid="email"]', "gestor@company.com");
    await page.fill('[data-testid="password"]', "test123");
    await page.click('[data-testid="login-button"]');

    // Aguarda redirecionamento
    await expect(page).toHaveURL("/dashboard");
  });

  test("gestor pode atribuir bits para colaborador da equipe", async ({
    page,
  }) => {
    await page.goto("/employees");

    // Busca por colaborador
    await page.fill('[data-testid="employee-search"]', "João Silva");
    await page.click('[data-testid="search-button"]');

    // Seleciona colaborador
    await expect(page.locator('[data-testid="employee-card"]')).toBeVisible();
    await page.click('[data-testid="employee-card-actions"]');
    await page.click('[data-testid="assign-bits-action"]');

    // Preenche formulário de atribuição
    await page.fill('[data-testid="bits-amount"]', "150");
    await page.fill(
      '[data-testid="bits-reason"]',
      "Excelente desempenho no projeto Q3"
    );

    // Submite formulário
    await page.click('[data-testid="submit-assign-bits"]');

    // Verifica sucesso
    await expect(page.locator('[data-testid="success-toast"]')).toContainText(
      "Bits atribuídos com sucesso"
    );

    // Verifica atualização no histórico
    await page.click('[data-testid="bits-history-tab"]');
    await expect(
      page.locator('[data-testid="history-entry"]').first()
    ).toContainText("150 bits");
    await expect(
      page.locator('[data-testid="history-entry"]').first()
    ).toContainText("Excelente desempenho");
  });

  test("não permite atribuir bits acima do limite", async ({ page }) => {
    await page.goto("/employees/123");
    await page.click('[data-testid="assign-bits-button"]');

    // Tenta inserir valor acima do limite
    await page.fill('[data-testid="bits-amount"]', "10000");
    await page.fill('[data-testid="bits-reason"]', "Valid reason");

    // Botão deve estar desabilitado
    await expect(page.locator('[data-testid="submit-button"]')).toBeDisabled();

    // Deve mostrar mensagem de erro
    await expect(page.locator('[data-testid="error-message"]')).toContainText(
      "Limite máximo de"
    );
  });

  test("valida permissões de atribuição", async ({ page }) => {
    // Tenta acessar colaborador de outra equipe
    await page.goto("/employees/456"); // Colaborador de outra equipe

    // Botão de atribuir bits não deve existir/estar visível
    await expect(
      page.locator('[data-testid="assign-bits-button"]')
    ).not.toBeVisible();

    // Ou deve mostrar mensagem de permissão
    await expect(
      page.locator('[data-testid="permission-message"]')
    ).toContainText("Você não tem permissão");
  });

  test("funciona offline com dados em cache", async ({ page, context }) => {
    // Visita página online primeiro para popular cache
    await page.goto("/employees");
    await expect(page.locator('[data-testid="employee-list"]')).toBeVisible();

    // Simula offline
    await context.setOffline(true);

    // Recarrega página
    await page.reload();

    // Deve mostrar dados do cache
    await expect(page.locator('[data-testid="employee-list"]')).toBeVisible();
    await expect(
      page.locator('[data-testid="offline-indicator"]')
    ).toContainText("Modo offline");
  });
});

// e2e/table-functionality.spec.ts
test.describe("Funcionalidades de Tabela", () => {
  test("filtragem e ordenação funcionam corretamente", async ({ page }) => {
    await page.goto("/employees");

    // Testa filtro por departamento
    await page.selectOption('[data-testid="department-filter"]', "tech");
    await expect(page.locator('[data-testid="employee-row"]')).toHaveCount(5);

    // Testa ordenação por nome
    await page.click('[data-testid="name-column-header"]');
    const firstEmployeeName = page
      .locator('[data-testid="employee-row"]')
      .first();
    await expect(firstEmployeeName).toContainText("Ana Silva");

    // Testa busca global
    await page.fill('[data-testid="global-search"]', "João");
    await expect(page.locator('[data-testid="employee-row"]')).toHaveCount(2);
  });

  test("paginação funciona corretamente", async ({ page }) => {
    await page.goto("/employees");

    // Verifica paginação inicial
    await expect(page.locator('[data-testid="page-info"]')).toContainText(
      "1 de 3"
    );

    // Navega para próxima página
    await page.click('[data-testid="next-page"]');
    await expect(page.locator('[data-testid="page-info"]')).toContainText(
      "2 de 3"
    );

    // Muda número de itens por página
    await page.selectOption('[data-testid="page-size-select"]', "20");
    await expect(page.locator('[data-testid="employee-row"]')).toHaveCount(20);
  });
});
```

        .send({ amount: 100, reason: "Test" })
        .expect(403);
    });

});
});

````

### E2E Testing (Playwright)

```typescript
// e2e/bits-assignment.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Bits Assignment Flow", () => {
  test("manager can assign bits to team member", async ({ page }) => {
    // Login como manager
    await page.goto("/login");
    await page.fill('[data-testid="username"]', "manager@company.com");
    await page.fill('[data-testid="password"]', "password123");
    await page.click('[data-testid="submit"]');

    // Navegar para atribuição
    await page.click('[data-testid="nav-bits-assignment"]');

    // Selecionar colaborador
    await page.click('[data-testid="employee-selector"]');
    await page.click('[data-testid="employee-john-doe"]');

    // Preencher formulário
    await page.fill('[data-testid="bits-amount"]', "100");
    await page.fill('[data-testid="reason"]', "Excellent work on Q3 project");

    // Submeter
    await page.click('[data-testid="submit-assignment"]');

    // Verificar sucesso
    await expect(page.locator('[data-testid="success-message"]')).toBeVisible();
    await expect(page.locator('[data-testid="success-message"]')).toContainText(
      "100 bits assigned successfully"
    );
  });
});
````

### Commands de Teste

```json
{
  "scripts": {
    "test": "vitest",
    "test:ci": "vitest run --coverage",
    "test:unit": "vitest run src/",
    "test:integration": "jest --testPathPattern=integration",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui"
  }
}
```

## Build e Deploy

### Environment Variables

```bash
# .env.example
# API Configuration
VITE_API_BASE_URL="https://api.bits.company.com"
VITE_HR_API_URL="https://hr-api.company.com"
VITE_AUTH_PROVIDER_URL="https://sso.company.com"

# Authentication
VITE_AUTH_REDIRECT_URL="http://localhost:5173/auth/callback"
VITE_AUTH_ISSUER="bits-admin"

# Monitoring
VITE_SENTRY_DSN="https://your-sentry-dsn"
VITE_APP_VERSION="1.0.0"
VITE_ENVIRONMENT="development"
```

### Build Process

```bash
# Desenvolvimento (Vite dev server)
pnpm dev          # Hot reload com HMR

# Preview da build
pnpm build        # Build otimizado para produção
pnpm preview      # Preview da build localmente

# Análise do bundle
pnpm build:analyze # Análise do tamanho do bundle
```

### Vite Configuration

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";
import { resolve } from "path";

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      "@": resolve(__dirname, "src"),
    },
  },
  build: {
    target: "es2020",
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ["vue", "vue-router", "pinia"],
          ui: ["@radix-ui/vue", "class-variance-authority"],
          query: ["@tanstack/vue-query"],
        },
      },
    },
  },
  server: {
    port: 5173,
    host: true,
  },
});
```

### Docker

```dockerfile
# Dockerfile
FROM node:22-alpine AS base
WORKDIR /app

# Install dependencies
FROM base AS deps
COPY package.json pnpm-lock.yaml ./
RUN corepack enable pnpm && pnpm install --frozen-lockfile

# Build application
FROM base AS builder
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN pnpm build

# Production image with nginx
FROM nginx:alpine AS runner
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```nginx
# nginx.conf
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Configuração para SPA (Vue Router history mode)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache para assets estáticos
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

## Troubleshooting

### Problemas Comuns

#### 1. Erro de Autenticação SSO

```bash
# Verificar variáveis de ambiente
echo $VITE_AUTH_PROVIDER_URL

# Debug de autenticação no console do browser
# Verificar network tab para requests de auth
```

#### 2. Problemas de Performance

```bash
# Análise de bundle
pnpm build:analyze

# Profile de componentes Vue
# Usar Vue DevTools Performance tab
```

#### 3. Problemas de APIs Externas

```bash
# Testar conectividade das APIs
curl -X GET $VITE_API_BASE_URL/health

# Verificar CORS no browser console
# Verificar network tab para status codes
```

### Debugging

#### Frontend (Vue DevTools)

- Instalar Vue DevTools no browser
- Usar Vite DevTools para análise de build
- TanStack Query DevTools para debug de queries

#### Build Issues

```bash
# Debug build com verbose
pnpm build --debug

# Limpar cache
pnpm clean
rm -rf node_modules
pnpm install
```

### Links Úteis

- [Vue.js 3 Documentation](https://vuejs.org/)
- [Vue DevTools](https://devtools.vuejs.org/)
- [Vite Documentation](https://vitejs.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Testing Library](https://testing-library.com/)
- [Playwright](https://playwright.dev/)
- [TanStack Query](https://tanstack.com/query/latest)
- [shadcn/ui Vue](https://ui.shadcn.com/)

---

Para dúvidas ou sugestões, entre em contato com a equipe de desenvolvimento ou abra uma issue no repositório.

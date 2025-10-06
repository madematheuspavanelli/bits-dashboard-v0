# ADR-006: TanStack Query, TanStack Table e Playwright

## Status

- Status: ✅ Aceito
- Decidido em: 2025-09-25
- Decidido por: Equipe de Desenvolvimento

## Contexto

Com o foco exclusivo no desenvolvimento frontend (consumindo APIs já existentes), precisávamos escolher ferramentas específicas para:

1. **Gerenciamento de Estado de Servidor**: Cache, sincronização e otimização de requests
2. **Tabelas Complexas**: Display de dados com filtros, paginação e ordenação
3. **Testes de Interface**: Testes end-to-end que simulem interações reais do usuário

### Requisitos Específicos:

- **Estado do Servidor**: Cache inteligente, background updates, offline support
- **Tabelas**: Performance com grandes datasets, funcionalidades enterprise
- **Testes UI**: Execução confiável, debugging fácil, CI/CD integration

## Decisão

### 1. TanStack Query (Vue Query) para Estado do Servidor

**Escolhemos TanStack Query** para gerenciamento de estado de servidor e cache.

**Benefícios:**

- Cache automático e inteligente
- Background refetching e sync
- Optimistic updates
- Retry automático em falhas
- Loading/error states automatizados
- DevTools integradas

### 2. TanStack Table + shadcn/ui para Tabelas

**Escolhemos TanStack Table integrado com shadcn/ui** para componentes de tabela.

**Benefícios:**

- Headless (integra perfeitamente com shadcn/ui)
- Performance com virtualização
- Funcionalidades enterprise (sorting, filtering, grouping)
- TypeScript nativo
- Extensibilidade total

### 3. Playwright para Testes de Interface

**Escolhemos Playwright** para testes end-to-end.

**Benefícios:**

- Multi-browser support (Chrome, Firefox, Safari)
- Auto-wait sem flaky tests
- Debug tools excelentes
- CI/CD otimizado
- Screenshots/videos automáticos
- Parallelização nativa

## Implementação

### TanStack Query Setup

```typescript
// composables/useApi.ts
import { useQuery, useMutation, useQueryClient } from "@tanstack/vue-query";

export function useEmployees() {
  return useQuery({
    queryKey: ["employees"],
    queryFn: () => $fetch("/api/employees"),
    staleTime: 5 * 60 * 1000, // 5 minutos
  });
}

export function useAssignBits() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data: AssignBitsRequest) =>
      $fetch("/api/bits/assign", { method: "POST", body: data }),
    onSuccess: () => {
      // Invalida cache relacionado
      queryClient.invalidateQueries({ queryKey: ["employees"] });
      queryClient.invalidateQueries({ queryKey: ["bits-history"] });
    },
  });
}
```

### TanStack Table + shadcn/ui

```vue
<template>
  <div class="space-y-4">
    <DataTableToolbar v-model:column-filters="columnFilters" />
    <DataTable :data="data" :columns="columns" />
    <DataTablePagination :table="table" />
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
} from "@tanstack/vue-table";

const columnHelper = createColumnHelper<Employee>();

const columns = [
  columnHelper.accessor("name", {
    header: "Nome",
    cell: (info) => info.getValue(),
  }),
  columnHelper.accessor("department", {
    header: "Departamento",
  }),
  columnHelper.display({
    id: "actions",
    cell: ({ row }) => h(EmployeeActions, { employee: row.original }),
  }),
];

const table = useVueTable({
  data: employees.value,
  columns,
  getCoreRowModel: getCoreRowModel(),
  getPaginationRowModel: getPaginationRowModel(),
  getSortedRowModel: getSortedRowModel(),
  getFilteredRowModel: getFilteredRowModel(),
});
</script>
```

### Playwright Testes

```typescript
// e2e/assign-bits.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Atribuição de Bits", () => {
  test("gestor pode atribuir bits para sua equipe", async ({ page }) => {
    await page.goto("/employees");

    // Localiza colaborador da equipe
    await page.click('[data-testid="employee-card-123"]');
    await page.click('[data-testid="assign-bits-button"]');

    // Preenche formulário
    await page.fill('[data-testid="bits-amount"]', "100");
    await page.fill(
      '[data-testid="bits-reason"]',
      "Excelente desempenho no projeto"
    );

    // Submite
    await page.click('[data-testid="submit-assign-bits"]');

    // Valida sucesso
    await expect(page.locator('[data-testid="success-toast"]')).toBeVisible();
    await expect(
      page.locator('[data-testid="employee-bits-total"]')
    ).toContainText("100");
  });

  test("não permite atribuição acima do limite", async ({ page }) => {
    await page.goto("/employees/123/assign-bits");

    await page.fill('[data-testid="bits-amount"]', "10000"); // Acima do limite

    await expect(page.locator('[data-testid="submit-button"]')).toBeDisabled();
    await expect(page.locator('[data-testid="error-message"]')).toContainText(
      "Limite máximo"
    );
  });
});
```

## Alternativas Consideradas

### SWR vs TanStack Query

- **Rejeitamos SWR**: Menos recursos, comunidade menor no Vue
- **TanStack Query**: Mais maduro, melhor integração Vue

### AG-Grid vs TanStack Table

- **Rejeitamos AG-Grid**: Licença paga, bundle size maior
- **TanStack Table**: Open source, headless, integra com shadcn/ui

### Cypress vs Playwright

- **Rejeitamos Cypress**: Mais lento, limitado a Chromium na versão free
- **Playwright**: Multi-browser, mais rápido, melhor experiência de debugging

## Configurações

### Playwright Config

```typescript
// playwright.config.ts
export default defineConfig({
  testDir: "./e2e",
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: "html",
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry",
  },
  projects: [
    { name: "chromium", use: { ...devices["Desktop Chrome"] } },
    { name: "firefox", use: { ...devices["Desktop Firefox"] } },
    { name: "webkit", use: { ...devices["Desktop Safari"] } },
  ],
});
```

## Impactos

### Positivos

- **Performance**: Cache inteligente reduz requests desnecessários
- **UX**: Loading states e otimistic updates melhoram percepção
- **Manutenibilidade**: Testes confiáveis reduzem bugs em produção
- **DX**: DevTools e debugging facilitam desenvolvimento

### Considerações

- **Bundle Size**: Adiciona ~50KB total (aceitável para benefícios)
- **Curva Aprendizado**: Time precisa se familiarizar com as APIs
- **Setup**: Configuração inicial mais complexa

## Status de Implementação

- [x] Configuração do TanStack Query no projeto
- [x] Criação de composables para APIs principais
- [x] Implementação de tabelas com TanStack Table
- [x] Setup do Playwright para testes E2E
- [ ] Migração de todos os fetches para TanStack Query
- [ ] Cobertura completa de testes E2E

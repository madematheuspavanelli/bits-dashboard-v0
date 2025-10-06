# ADR-003: Estratégia de Cache Frontend

## Status

- Status: ✅ Aceito
- Decidido em: 2025-09-24
- Decidido por: Equipe de Desenvolvimento Frontend

## Contexto

O frontend precisa de uma estratégia de cache eficiente para otimizar performance e experiência do usuário:

### Requisitos:

- **Performance**: Reduzir tempo de carregamento de dados frequentes
- **Offline-first**: Funcionalidades básicas disponíveis sem internet
- **UX**: Reduzir loading states através de dados em cache
- **Network Efficiency**: Minimizar requests desnecessários às APIs
- **Data Freshness**: Balance entre cache e dados atualizados

### Padrões de Acesso Identificados:

- **Listagem de colaboradores**: Consultada frequentemente, muda pouco
- **Dados do usuário logado**: Usado em múltiplas telas
- **Histórico de bits**: Read-heavy, dados imutáveis após criação
- **Preferências de UI**: Estado local (filtros, paginação)

## Decisão

**Implementaremos estratégia de cache multi-camada com TanStack Query + Service Worker**:

### Arquitetura de Cache:

1. **TanStack Query Cache**: Cache inteligente de dados da API
2. **Browser Cache**: Assets estáticos e recursos
3. **Service Worker**: Cache offline para funcionalidades críticas
4. **LocalStorage**: Preferências e configurações de UI
5. **SessionStorage**: Dados temporários da sessão

### TanStack Query como Cache Principal:

```typescript
// Configuração global de cache
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutos
      gcTime: 10 * 60 * 1000, // 10 minutos
      retry: 3,
      retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
    },
  },
});
```

## Alternativas Consideradas

### Cache apenas no Browser

**Rejeitada por:**

- Dados perdidos ao fechar browser
- Não funciona bem para aplicações de longa duração
- Cache limitado por políticas do browser

### localStorage para Dados da API

**Rejeitada por:**

- Não possui invalidação inteligente
- Dificulta sincronização de dados
- Problemas de consistência

### Cache Simples com Axios/Fetch

**Rejeitada por:**

- Não possui features avançadas (background refresh, optimistic updates)
- Invalidação manual complexa
- Sem handling automático de loading states

## Implementação

### 1. Cache Strategies por Tipo de Dados

```typescript
// Cache de colaboradores (muda raramente)
export function useEmployees(filters?: EmployeeFilters) {
  return useQuery({
    queryKey: ["employees", filters],
    queryFn: () => fetchEmployees(filters),
    staleTime: 10 * 60 * 1000, // 10 minutos
    gcTime: 30 * 60 * 1000, // 30 minutos
  });
}

// Cache de dados do usuário (crítico, muda pouco)
export function useCurrentUser() {
  return useQuery({
    queryKey: ["currentUser"],
    queryFn: fetchCurrentUser,
    staleTime: 5 * 60 * 1000, // 5 minutos
    gcTime: Infinity, // Manter sempre em memória
  });
}

// Cache de histórico (imutável após criação)
export function useBitsHistory(params: HistoryParams) {
  return useQuery({
    queryKey: ["bitsHistory", params],
    queryFn: () => fetchBitsHistory(params),
    staleTime: Infinity, // Nunca fica stale
    gcTime: 60 * 60 * 1000, // 1 hora
  });
}
```

### 2. Invalidation Patterns

```typescript
// Invalidação após mutações
export function useAssignBits() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: assignBits,
    onSuccess: (data, variables) => {
      // Invalida listas que podem ter mudado
      queryClient.invalidateQueries({ queryKey: ["employees"] });
      queryClient.invalidateQueries({ queryKey: ["bitsHistory"] });

      // Atualização otimista do colaborador específico
      queryClient.setQueryData(
        ["employee", variables.employeeId],
        (old: Employee) => ({
          ...old,
          bitsBalance: old.bitsBalance + variables.amount,
        })
      );
    },
  });
}
```

### 3. Service Worker para Cache Offline

```typescript
// public/sw.js (Service Worker)
const CACHE_NAME = "bits-admin-v1";

// Cache de dados críticos para offline
self.addEventListener("fetch", (event) => {
  if (event.request.url.includes("/api/employees")) {
    event.respondWith(
      caches.match(event.request).then((response) => {
        if (response) {
          // Retorna cache e faz fetch em background
          fetch(event.request).then((fetchResponse) => {
            const responseClone = fetchResponse.clone();
            caches.open(CACHE_NAME).then((cache) => {
              cache.put(event.request, responseClone);
            });
          });
          return response;
        }
        return fetch(event.request);
      })
    );
  }
});
```

## Consequências

### Positivas

- **Performance**: Redução significativa de loading states
- **Network Efficiency**: 60-80% menos requests às APIs
- **Offline Support**: Funcionalidades básicas disponíveis offline
- **UX**: Navegação mais fluida com dados em cache
- **Developer Experience**: TanStack Query elimina complexidade de cache manual

### Negativas

- **Memory Usage**: Cache em memória pode crescer com uso prolongado
- **Complexity**: Estratégias de invalidação precisam ser bem pensadas
- **Bundle Size**: TanStack Query + Service Worker adiciona ~50KB

### Métricas de Sucesso

- **Cache Hit Rate**: > 70% para requests de colaboradores
- **Time to Interactive**: < 2s para usuários retornando
- **Network Requests**: Redução de 60% em requests repetitivos

### Cache Invalidation Strategies:

```javascript
// Event-driven invalidation
const invalidationEvents = {
  "employee.updated": ["employee:*", "reports:*"],
  "bits.assigned": ["bits_history:*", "reports:*", "dashboard:*"],
  "user.role.changed": ["session:*", "permissions:*"],
};

// Time-based cleanup
const cleanupSchedules = {
  expired_sessions: { cron: "*/15 * * * *" }, // Every 15min
  old_reports: { cron: "0 2 * * *" }, // Daily 2AM
  cache_stats: { cron: "0 */6 * * *" }, // Every 6h
};
```

### TanStack Query Configuration:

```typescript
// plugins/tanstack-query.client.ts
import { QueryClient } from "@tanstack/vue-query";

export default defineNuxtPlugin((nuxtApp) => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 5 * 60 * 1000, // 5 minutes
        gcTime: 30 * 60 * 1000, // 30 minutes (was cacheTime)
        retry: (failureCount, error) => {
          // Don't retry on 4xx errors (except 408, 429)
          if (
            error.status >= 400 &&
            error.status < 500 &&
            error.status !== 408 &&
            error.status !== 429
          ) {
            return false;
          }
          return failureCount < 3;
        },
        refetchOnWindowFocus: false,
        refetchOnMount: true,
      },
    },
  });

  nuxtApp.vueApp.use(VueQueryPlugin, { queryClient });
});
```

### Browser Cache Integration:

```typescript
// composables/useOptimizedQuery.ts
export const useOptimizedQuery = <T>(
  key: string[],
  fetchFn: () => Promise<T>,
  options: {
    staleTime?: number;
    gcTime?: number;
    enableOffline?: boolean;
    priority?: "high" | "medium" | "low";
  } = {}
) => {
  const queryKey = computed(() => key);

  const queryOptions = computed(() => ({
    queryKey: queryKey.value,
    queryFn: fetchFn,
    staleTime: options.staleTime ?? getStaleTimeByPriority(options.priority),
    gcTime: options.gcTime ?? 30 * 60 * 1000,
    networkMode: options.enableOffline ? "offlineFirst" : "online",
    meta: {
      priority: options.priority ?? "medium",
    },
  }));

  return useQuery(queryOptions);
};

const getStaleTimeByPriority = (priority = "medium") => {
  const times = {
    high: 1 * 60 * 1000, // 1 minute - real-time data
    medium: 5 * 60 * 1000, // 5 minutes - normal data
    low: 30 * 60 * 1000, // 30 minutes - static data
  };
  return times[priority];
};
```

### Service Worker Cache Strategy:

```typescript
// nuxt.config.ts - PWA Configuration
export default defineNuxtConfig({
  pwa: {
    strategies: "injectManifest",
    workbox: {
      navigateFallback: null,
      runtimeCaching: [
        {
          urlPattern: ({ url }) => url.pathname.startsWith("/api/employees"),
          handler: "StaleWhileRevalidate",
          options: {
            cacheName: "employees-cache",
            expiration: {
              maxEntries: 100,
              maxAgeSeconds: 60 * 60 * 4, // 4 hours
            },
          },
        },
        {
          urlPattern: ({ url }) => url.pathname.startsWith("/api/reports"),
          handler: "CacheFirst",
          options: {
            cacheName: "reports-cache",
            expiration: {
              maxEntries: 50,
              maxAgeSeconds: 60 * 60 * 24, // 24 hours
            },
          },
        },
      ],
    },
  },
});
```

### Monitoring e Métricas:

- **Cache Hit Rate**: Monitored via TanStack Query DevTools
- **Memory Usage**: Browser DevTools Memory tab monitoring
- **Network Requests**: Reduced API calls tracking
- **Offline Capability**: Service Worker cache effectiveness
- **Query Performance**: Background refetch and error rates

### Cache Warming Strategy:

```typescript
// composables/usePrefetch.ts - Strategic prefetching
export const usePrefetchStrategy = () => {
  const queryClient = useQueryClient();

  const prefetchEmployeeData = async (userId: string) => {
    // Prefetch user profile when hovering
    await queryClient.prefetchQuery({
      queryKey: ["employee", userId],
      queryFn: () => $fetch(`/api/employees/${userId}`),
      staleTime: 5 * 60 * 1000,
    });

    // Prefetch related data
    await queryClient.prefetchQuery({
      queryKey: ["employee-bits", userId],
      queryFn: () => $fetch(`/api/employees/${userId}/bits`),
      staleTime: 1 * 60 * 1000,
    });
  };

  const prefetchDashboardData = async () => {
    // Prefetch dashboard data on app init
    const queries = [
      { key: ["dashboard", "metrics"], endpoint: "/api/dashboard/metrics" },
      {
        key: ["dashboard", "recent"],
        endpoint: "/api/dashboard/recent-activity",
      },
    ];

    await Promise.all(
      queries.map(({ key, endpoint }) =>
        queryClient.prefetchQuery({
          queryKey: key,
          queryFn: () => $fetch(endpoint),
          staleTime: 2 * 60 * 1000,
        })
      )
    );
  };

  return { prefetchEmployeeData, prefetchDashboardData };
};
```

## Links Relacionados

- [TanStack Query Best Practices](https://tanstack.com/query/latest/docs/react/guides/best-practices)
- [Browser Cache Strategies](link-interno)
- [Performance Monitoring Setup](link-interno)
- [PWA Cache Configuration](link-interno)

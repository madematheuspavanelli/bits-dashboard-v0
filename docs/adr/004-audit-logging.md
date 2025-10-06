# ADR-004: Logs e Monitoramento Frontend

## Status

- Status: ✅ Aceito
- Decidido em: 2025-09-24
- Decidido por: Equipe de Desenvolvimento

## Contexto

Um frontend moderno precisa de observabilidade adequada para:

### Requisitos de Monitoramento:

- **Error Tracking**: Captura de erros JavaScript em produção
- **Performance Monitoring**: Core Web Vitals e métricas de UX
- **User Analytics**: Comportamento do usuário e funnel de conversão
- **Real User Monitoring**: Performance real dos usuários
- **Debug Capabilities**: Logs estruturados para desenvolvimento

### Tipos de Eventos para Monitorar:

- **Runtime Errors**: Erros JavaScript, promises rejeitadas, network failures
- **Performance**: Page load, route transitions, bundle sizes
- **User Interactions**: Clicks, form submissions, navigation patterns
- **API Calls**: Success/failure rates, response times, retry attempts
- **Feature Usage**: Adoção de funcionalidades, feature flags

## Decisão

**Implementaremos observabilidade frontend com ferramentas modernas** usando:

### Arquitetura de Monitoramento:

1. **Error Tracking**: Sentry para capture de errors em produção
2. **Performance Monitoring**: Vercel Analytics + Web Vitals
3. **User Analytics**: Vercel Analytics para comportamento
4. **Development Logging**: Console estruturado + debug levels
5. **API Monitoring**: TanStack Query DevTools + network tracking

### Ferramentas por Categoria:

- **Development**: Console.log estruturado, Vue DevTools, TanStack Query DevTools
- **Production**: Sentry error tracking, Vercel Analytics, Core Web Vitals
- **Performance**: Lighthouse CI, Bundle Analyzer, Route-based splitting
- **User Experience**: Feature flags (Vercel), A/B testing capabilities

## Alternativas Consideradas

### 1. DataDog RUM

- **Prós**: Completo, dashboards avançados
- **Contras**: Muito caro para projeto small-to-medium, overkill
- **Decisão**: Rejected - custo-benefício inadequado

### 2. Google Analytics 4

- **Prós**: Gratuito, bem estabelecido
- **Contras**: Foco em marketing vs desenvolvimento, GDPR complexo
- **Decisão**: Rejected - não atende necessidades técnicas

### 3. Self-hosted Solution (Plausible + ELK)

- **Prós**: Controle total, privacidade
- **Contras**: Overhead de manutenção significativo
- **Decisão**: Rejected - não temos recursos para self-hosting

## Detalhamento da Implementação

### Error Tracking com Sentry

```typescript
// plugins/sentry.client.ts
import * as Sentry from "@sentry/vue";

export default defineNuxtPlugin((nuxtApp) => {
  if (process.env.NODE_ENV !== "production") return;

  Sentry.init({
    app: nuxtApp.vueApp,
    dsn: useRuntimeConfig().public.sentryDsn,
    environment: useRuntimeConfig().public.environment,
    tracesSampleRate: 0.1,
    replaysOnErrorSampleRate: 1.0,
    integrations: [
      new Sentry.BrowserTracing({
        routingInstrumentation: Sentry.vueRouterInstrumentation(
          nuxtApp.$router
        ),
      }),
    ],
  });
});
```

### Performance Monitoring

```typescript
// composables/useWebVitals.ts
export const useWebVitals = () => {
  const reportWebVitals = (metric: any) => {
    // Vercel Analytics integration
    if (window.va) {
      window.va("track", "Web Vitals", {
        name: metric.name,
        value: metric.value,
        rating: metric.rating,
      });
    }
  };

  return { reportWebVitals };
};
```

### Structured Logging for Development

```typescript
// utils/logger.ts
type LogLevel = "debug" | "info" | "warn" | "error";

interface LogContext {
  component?: string;
  action?: string;
  userId?: string;
  metadata?: Record<string, any>;
}

export const logger = {
  debug: (message: string, context?: LogContext) => {
    if (process.env.NODE_ENV === "development") {
      console.debug(`[DEBUG] ${message}`, context);
    }
  },

  info: (message: string, context?: LogContext) => {
    console.info(`[INFO] ${message}`, context);
  },

  warn: (message: string, context?: LogContext) => {
    console.warn(`[WARN] ${message}`, context);
    // Em produção, enviar para Sentry como breadcrumb
  },

  error: (message: string, error?: Error, context?: LogContext) => {
    console.error(`[ERROR] ${message}`, { error, ...context });

    if (process.env.NODE_ENV === "production") {
      Sentry.captureException(error || new Error(message), {
        extra: context,
      });
    }
  },
};
```

### API Monitoring Integration

```typescript
// api/base.ts - Integration with TanStack Query
export const createApiClient = () => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        onError: (error) => {
          logger.error("API Query Error", error as Error, {
            component: "ApiClient",
            action: "query",
          });
        },
      },
      mutations: {
        onError: (error) => {
          logger.error("API Mutation Error", error as Error, {
            component: "ApiClient",
            action: "mutation",
          });
        },
      },
    },
  });

  return queryClient;
};
```

## Implementação Progressiva

### Fase 1: Desenvolvimento (Imediato)

- ✅ Logger estruturado com níveis
- ✅ Vue DevTools integration
- ✅ TanStack Query DevTools
- ✅ Console debugging tools

### Fase 2: Error Tracking (Pré-produção)

- 🔄 Sentry integration
- 🔄 Error boundaries em componentes críticos
- 🔄 Unhandled promise rejection capture
- 🔄 Network error tracking

### Fase 3: Analytics (Pós-lançamento)

- 📋 Vercel Analytics integration
- 📋 Core Web Vitals tracking
- 📋 Feature usage analytics
- 📋 Conversion funnel tracking

### Fase 4: Otimização (Ongoing)

- 📋 Performance budgets
- 📋 A/B testing capabilities
- 📋 Advanced user segmentation
- 📋 Predictive analytics

## Monitoramento de Compliance

### Privacy by Design

- **GDPR Compliance**: Todos os analytics são anonymized por padrão
- **Data Minimization**: Coletamos apenas métricas necessárias
- **Consent Management**: Feature flags para controle de tracking
- **Data Retention**: Automatic cleanup após 90 dias

### Security Monitoring

- **CSP Violations**: Monitorar e alertar sobre violations
- **XSS Attempts**: Detection via Sentry error patterns
- **API Abuse**: Rate limiting tracking e alerting
- **Authentication Failures**: Integration com SSO provider logs

## Consequências

### Positivas

✅ **Observabilidade Completa**: Visibility total em produção  
✅ **Fast Detection**: Identificação rápida de issues  
✅ **Data-Driven**: Decisões baseadas em métricas reais  
✅ **Cost-Effective**: Ferramentas adequadas ao porte do projeto  
✅ **Developer Experience**: Debugging facilitado

### Negativas

⚠️ **Setup Overhead**: Configuração inicial das ferramentas  
⚠️ **Learning Curve**: Equipe precisa aprender ferramentas  
⚠️ **Bundle Size**: Sentry adiciona ~30KB ao bundle  
⚠️ **Privacy Concerns**: Necessário gerenciar consent adequadamente

### Riscos e Mitigações

| Risco                          | Probabilidade | Impacto | Mitigação                         |
| ------------------------------ | ------------- | ------- | --------------------------------- |
| Performance impact do tracking | Média         | Médio   | Lazy loading, sampling rates      |
| Vendor lock-in com Sentry      | Baixa         | Alto    | APIs abstraídas, fácil migração   |
| GDPR violations                | Baixa         | Alto    | Privacy by design, regular audits |
| False positives em alerting    | Alta          | Baixo   | Threshold tuning, smart filtering |

## Revisão e Evolução

- **Revisão Mensal**: Métricas de error rates, performance trends
- **Quarterly Review**: Cost analysis, feature adoption rates
- **Annual Audit**: Privacy compliance, tool effectiveness
- **Continuous**: Alert tuning, dashboard optimization

---

**Próximas ADRs relacionadas:**

- ADR-007: Feature Flags Strategy
- ADR-008: Privacy and GDPR Compliance
- ADR-009: Performance Budgets and Optimization

## Notas de Implementação

### Structured Logging Format:

```javascript
const auditLogSchema = {
  timestamp: 'ISO8601',
  eventId: 'UUID',
  userId: 'string',
  userRole: 'string',
  action: 'string',          // bits.assign, report.export, etc.
  resource: 'string',        // employee.123, report.monthly
  result: 'success|failure|partial',
  details: 'object',         // Action-specific data
  ip: 'string',
  userAgent: 'string',
  sessionId: 'string',
  correlationId: 'string',   // Request tracking
  severity: 'info|warn|error|critical'
}

// Example audit log
{
  "timestamp": "2025-09-24T10:30:00.000Z",
  "eventId": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "userId": "user.manager.123",
  "userRole": "gestor",
  "action": "bits.assign",
  "resource": "employee.456",
  "result": "success",
  "details": {
    "bitsAmount": 100,
    "reason": "Excellent performance in Q3",
    "previousBalance": 250,
    "newBalance": 350
  },
  "ip": "192.168.1.100",
  "userAgent": "Mozilla/5.0...",
  "sessionId": "sess_abc123",
  "correlationId": "req_xyz789",
  "severity": "info"
}
```

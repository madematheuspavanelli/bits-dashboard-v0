# ADR-002: Estratégia de Autenticação Frontend

## Status

- Status: ✅ Aceito
- Decidido em: 2025-09-24
- Decidido por: Equipe de Desenvolvimento Frontend

## Contexto

O frontend da área administrativa de Bits precisa integrar com o sistema de autenticação corporativo existente, sem implementar lógica de autenticação própria.

### Requisitos:

- **Integração SSO**: Usar sistema corporativo existente (SAML 2.0)
- **UX Seamless**: Login transparente sem quebrar fluxo do usuário
- **Token Management**: Gerenciar JWT tokens de forma segura
- **Role-based UI**: Interface adaptada por perfil (gestor/RH/admin)
- **Development**: Funcionar em ambiente de desenvolvimento

## Decisão

**Implementaremos integração frontend com SSO corporativo + gerenciamento de JWT tokens**:

### Arquitetura de Autenticação:

1. **SSO Integration**: Redirecionamento para sistema corporativo
2. **Token Storage**: JWT em httpOnly cookies (quando possível) ou sessionStorage
3. **Auto-refresh**: TanStack Query para refresh automático de tokens
4. **Role-based Navigation**: Guards de rota baseados em roles
5. **Development Fallback**: Mock auth para desenvolvimento local

### Fluxo de Autenticação:

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant SSO
    participant BitsAPI

    User->>Frontend: Acessa aplicação
    Frontend->>Frontend: Verifica token local
    alt Token não existe ou expirado
        Frontend->>SSO: Redirect para login
        SSO->>User: Mostra tela de login
        User->>SSO: Faz login
        SSO->>Frontend: Redirect com código/token
        Frontend->>BitsAPI: Troca código por JWT
        BitsAPI->>Frontend: Retorna JWT + user data
    end
    Frontend->>User: Mostra aplicação autenticada
```

## Alternativas Consideradas

### Implementar Autenticação Local

**Rejeitada por:**

- Não integra com sistema corporativo existente
- Usuários teriam que gerenciar múltiplas credenciais
- Não aproveitaria políticas de segurança corporativas

### OAuth 2.0 Direto

**Rejeitada por:**

- Sistema corporativo usa SAML 2.0
- Maior complexidade de integração
- Frontend teria que gerenciar fluxo OAuth completo

### Session-only (sem JWT)

**Rejeitada por:**

- Dificulta integração com APIs externas
- Menos flexível para aplicação SPA
- Problemas com CORS e domínios cruzados

## Implementação Frontend

### 1. Auth Composable

```typescript
// composables/useAuth.ts
export function useAuth() {
  const user = ref<User | null>(null);
  const isAuthenticated = computed(() => !!user.value);

  const login = async () => {
    if (process.env.NODE_ENV === "development") {
      // Mock auth para desenvolvimento
      user.value = mockUser;
      return;
    }

    // Redirect para SSO corporativo
    window.location.href = `/api/auth/sso/login?redirect=${window.location.pathname}`;
  };

  const logout = async () => {
    await $fetch("/api/auth/logout", { method: "POST" });
    user.value = null;
    await navigateTo("/login");
  };

  return { user, isAuthenticated, login, logout };
}
```

### 2. Route Guards

```typescript
// middleware/auth.global.ts
export default defineNuxtRouteMiddleware((to) => {
  const { isAuthenticated } = useAuth();

  if (!isAuthenticated.value && to.path !== "/login") {
    return navigateTo("/login");
  }
});
```

### 3. Role-based Components

```vue
<!-- components/RoleGuard.vue -->
<template>
  <div v-if="hasPermission">
    <slot />
  </div>
  <div v-else-if="showFallback">
    <slot name="fallback">
      <p>Você não tem permissão para visualizar este conteúdo.</p>
    </slot>
  </div>
</template>

<script setup lang="ts">
interface Props {
  roles: Array<"gestor" | "rh" | "admin">;
  showFallback?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
  showFallback: true,
});

const { user } = useAuth();

const hasPermission = computed(
  () => user.value && props.roles.includes(user.value.role)
);
</script>
```

### 4. HTTP Interceptor

```typescript
// plugins/auth-interceptor.client.ts
export default defineNuxtPlugin(() => {
  const { logout } = useAuth();

  // Intercepta responses para logout automático
  $fetch.create({
    onResponseError({ response }) {
      if (response.status === 401) {
        logout();
      }
    },
  });
});
```

## Consequências

### Positivas

- **UX Superior**: Login transparente via SSO corporativo
- **Segurança**: Aproveitamento de políticas corporativas existentes
- **Simplicidade**: Frontend não gerencia credenciais
- **Flexibilidade**: Funciona tanto com SSO quanto mock em desenvolvimento
- **Manutenção**: Autenticação gerenciada pela infra corporativa

### Negativas

- **Dependência**: Acoplamento com sistema SSO corporativo
- **Desenvolvimento**: Necessidade de mocks para desenvolvimento local
- **Debugging**: Mais complexo debuggar fluxos de SSO

### Riscos Mitigados

- **Token Expiry**: TanStack Query gerencia refresh automático
- **Network Issues**: Graceful fallback para login manual
- **Development**: Mock completo para desenvolvimento offline

## Configuração de Ambiente

```bash
# Development
VITE_SSO_ENABLED=false
VITE_MOCK_AUTH=true

# Production
VITE_SSO_ENABLED=true
VITE_MOCK_AUTH=false
VITE_SSO_LOGIN_URL=https://sso.company.com/login
```

```javascript
const roles = {
  gestor: {
    permissions: ["bits:assign:team", "reports:view:team"],
    restrictions: { teamOnly: true },
  },
  rh: {
    permissions: ["bits:assign:all", "reports:view:all", "employees:manage"],
    restrictions: {},
  },
  admin: {
    permissions: ["*"], // All permissions
    mfaRequired: true,
    auditLevel: "detailed",
  },
};
```

### JWT Payload:

```javascript
{
  "sub": "user-id",
  "iat": 1695556800,
  "exp": 1695585600,
  "role": "gestor",
  "permissions": ["bits:assign:team"],
  "teamId": "team-123",
  "mfaVerified": false
}
```

### Configuração por Ambiente:

- **Production**: SAML SSO obrigatório
- **Staging**: SAML SSO + OAuth fallback
- **Development**: OAuth local + mock users

### Middleware de Proteção:

```javascript
// Nuxt middleware
export default defineNuxtRouteMiddleware((to) => {
  const { isAuthenticated, hasPermission } = useAuth();

  if (!isAuthenticated()) {
    return navigateTo("/login");
  }

  if (!hasPermission(to.meta.requiredPermission)) {
    throw createError({ statusCode: 403 });
  }
});
```

### Bibliotecas:

- **Frontend**: Composable customizado para SAML SSO integration
- **External**: SSO Provider (SAML IdP) gerenciado pela empresa
- **Token Storage**: Secure HTTP-only cookies ou localStorage com encryption

## Links Relacionados

- [Corporate SSO Integration Guide](link-interno)
- [SAML Configuration Template](link-interno)
- [Security Best Practices](link-interno)
- [JWT Security Checklist](link-interno)

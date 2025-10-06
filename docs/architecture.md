# Arquitetura - Bits Área Administrativa

## Visão Geral

A Área Administrativa de Bits é uma aplicação web moderna construída seguindo princípios de Clean Architecture e separação clara de responsabilidades. O sistema se conecta às APIs já existentes do backend de Bits, fornecendo uma interface intuitiva para gestores e RH gerenciarem a atribuição da moeda interna.

### Princípios Arquiteturais

- **Separação de Responsabilidades**: Frontend focado em UI/UX, backend em lógica de negócio
- **API First**: Todas as funcionalidades expostas via API REST
- **Escalabilidade**: Arquitetura preparada para crescimento
- **Segurança**: Autenticação e autorização em múltiplas camadas
- **Observabilidade**: Logs, métricas e rastreamento distribuído

## Diagramas C4 - Arquitetura Frontend

### Nível 1: Contexto do Sistema

**O que mostra**: O frontend como um todo e suas conexões externas (usuários, APIs, serviços).

```mermaid
C4Context
    title Bits Admin - Contexto do Sistema Frontend

    Person(gestor, "Gestor", "Líder de equipe que atribui bits aos colaboradores")
    Person(rh, "RH", "Profissional de RH que distribui bits em campanhas")
    Person(admin, "Admin", "Administrador que monitora o sistema")

    System(bits_admin_frontend, "Bits Admin Frontend", "SPA Vue.js para gestão de bits")

    System_Ext(bits_api, "Bits API Backend", "API REST já existente com lógica de negócio")
    System_Ext(corporate_sso, "SSO Corporativo", "Autenticação SAML/OAuth da empresa")
    System_Ext(hr_system, "Sistema RH", "Base de dados de colaboradores")
    System_Ext(sentry, "Sentry", "Monitoramento de erros frontend")
    System_Ext(vercel, "Vercel Analytics", "Métricas de performance e uso")

    Rel(gestor, bits_admin_frontend, "Atribui bits", "HTTPS")
    Rel(rh, bits_admin_frontend, "Gerencia campanhas", "HTTPS")
    Rel(admin, bits_admin_frontend, "Monitora sistema", "HTTPS")

    Rel(bits_admin_frontend, bits_api, "Consome dados", "REST/JSON")
    Rel(bits_admin_frontend, corporate_sso, "Autentica via SSO", "SAML/OAuth")
    Rel(bits_admin_frontend, hr_system, "Busca colaboradores", "REST/JSON")
    Rel(bits_admin_frontend, sentry, "Reporta erros", "HTTPS")
    Rel(bits_admin_frontend, vercel, "Envia métricas", "HTTPS")
```

### Nível 2: Containers - Ecossistema Frontend

**O que mostra**: Como o frontend é estruturado, entregue e integrado.

```mermaid
C4Container
    title Bits Admin - Ecossistema Frontend (Containers)

    Person(users, "Usuários", "Gestores, RH e Admins")

    Container_Boundary(frontend_ecosystem, "Ecossistema Frontend") {
        Container(spa_app, "Bits Admin SPA", "Vue 3 + Nuxt 3", "Aplicação Single Page responsiva")
        Container(vite_build, "Vite Build System", "Vite + TypeScript", "Build, HMR e otimização")
        Container(msw_mocks, "MSW Mock Service", "Mock Service Worker", "APIs mockadas para desenvolvimento")
        Container(pwa_service_worker, "PWA Service Worker", "Workbox", "Cache offline e notificações")
    }

    Container_Boundary(deployment, "Deploy & CDN") {
        Container(vercel_edge, "Vercel Edge Network", "CDN Global", "Distribuição e cache de assets")
        Container(vercel_functions, "Edge Functions", "Serverless", "SSR dinâmico quando necessário")
    }

    System_Ext(bits_api, "Bits API Backend")
    System_Ext(corporate_sso, "SSO Corporativo")
    System_Ext(monitoring, "Sentry + Analytics")

    Rel(users, vercel_edge, "Acessa aplicação", "HTTPS")
    Rel(vercel_edge, spa_app, "Serve assets", "HTTP/2")
    Rel(vercel_edge, vercel_functions, "SSR quando necessário")

    Rel(spa_app, vite_build, "Build otimizado")
    Rel(spa_app, msw_mocks, "APIs mock (dev)", "HTTP")
    Rel(spa_app, pwa_service_worker, "Cache offline")

    Rel(spa_app, bits_api, "Dados de produção", "REST/JSON")
    Rel(spa_app, corporate_sso, "Autenticação", "OAuth/SAML")
    Rel(spa_app, monitoring, "Telemetria", "HTTPS")

    UpdateRelStyle(spa_app, msw_mocks, $textColor="orange", $lineColor="orange", $offsetY="-10")
```

### Nível 3: Componentes - Arquitetura Interna Frontend

**O que mostra**: Como o frontend é organizado internamente (features, camadas, fluxo de dados).

```mermaid
C4Component
    title Bits Admin SPA - Arquitetura Interna (Feature-Sliced Design)

    Container_Boundary(spa_architecture, "Bits Admin SPA (Vue 3 + FSD)") {
        Component(app_layer, "App Layer", "Nuxt 3 + Pinia", "Configuração global: router, store, providers")

        ComponentDb(tanstack_query, "TanStack Query", "Cache & Estado Server", "Gerencia dados das APIs com cache inteligente")

        Component(pages_layer, "Pages Layer", "Vue Router", "Rotas: /dashboard, /employees, /reports")
        Component(widgets_layer, "Widgets Layer", "Composição", "Employee-table, bits-summary, navigation")
        Component(features_layer, "Features Layer", "Lógica de Negócio", "assign-bits, employee-search, auth-flow")
        Component(entities_layer, "Entities Layer", "Modelos", "Employee, Bits, User (tipos + validação)")
        Component(shared_layer, "Shared Layer", "shadcn/ui + Utils", "Design system, HTTP client, helpers")

        ComponentDb(pinia_store, "Pinia Store", "Estado Global", "Auth state, user preferences, UI state")
    }

    Container_Ext(bits_api, "Bits API Backend")
    System_Ext(browser_storage, "Browser Storage", "LocalStorage + SessionStorage")

    Rel(app_layer, pages_layer, "Configura rotas")
    Rel(pages_layer, widgets_layer, "Compõe widgets")
    Rel(widgets_layer, features_layer, "Usa funcionalidades")
    Rel(features_layer, entities_layer, "Manipula modelos")
    Rel(features_layer, shared_layer, "Usa UI components")

    Rel(features_layer, tanstack_query, "Faz requests")
    Rel(tanstack_query, bits_api, "HTTP requests", "REST/JSON")
    Rel(app_layer, pinia_store, "Estado global")
    Rel(shared_layer, browser_storage, "Persiste preferências")

    UpdateRelStyle(features_layer, tanstack_query, $textColor="blue", $lineColor="blue")
    UpdateRelStyle(tanstack_query, bits_api, $textColor="blue", $lineColor="blue")
```

### Nível 4: Código - Componentes Críticos (Opcional)

**O que mostra**: Implementação detalhada de partes críticas e padrões arquiteturais.

```mermaid
C4Component
    title Shared Layer - Design System e Padrões Críticos

    Container_Boundary(shared_critical, "Shared Layer - Componentes Base") {
        Component(ui_primitives, "UI Primitives", "shadcn/ui base", "Button, Input, Table, Card - componentes atômicos")
        Component(composite_components, "Composite Components", "Business Logic", "DataTable, FormBuilder, SearchBox")
        Component(hooks_composables, "Hooks/Composables", "Vue Composition", "useEmployees, useAssignBits, useAuth")
        Component(http_client, "HTTP Client", "$fetch + Interceptors", "Request/response handling, auth injection")
        Component(validation_schemas, "Validation", "Zod Schemas", "Employee, BitsTransaction, User schemas")
    }

    Container_Boundary(tanstack_integration, "TanStack Integration") {
        Component(query_hooks, "Query Composables", "useQuery/useMutation", "Cache, background sync, optimistic updates")
        Component(table_components, "Table Components", "TanStack Table", "Sorting, filtering, pagination, virtualization")
    }

    ComponentDb(cache_layer, "Query Cache", "TanStack Query Cache", "In-memory cache com invalidação inteligente")
    System_Ext(api_endpoints, "REST Endpoints")

    Rel(composite_components, ui_primitives, "Compõe componentes")
    Rel(hooks_composables, http_client, "Faz requests")
    Rel(hooks_composables, validation_schemas, "Valida dados")
    Rel(query_hooks, cache_layer, "Gerencia cache")
    Rel(query_hooks, api_endpoints, "HTTP requests")
    Rel(table_components, query_hooks, "Consome dados")
    Rel(http_client, api_endpoints, "REST calls")

    UpdateRelStyle(query_hooks, cache_layer, $textColor="green", $lineColor="green")
    UpdateRelStyle(hooks_composables, query_hooks, $textColor="purple", $lineColor="purple")
```

### Justificativa da Abordagem C4 para Frontend

Esta implementação do modelo C4 foi adaptada especificamente para projetos **frontend-first**, onde:

#### **Nível 1 - Contexto**: Foca no ecossistema completo

- **Usuários**: Diferentes personas que interagem com o frontend
- **Sistemas Externos**: APIs consumidas, serviços de terceiros usados diretamente pelo frontend
- **Serviços de Observabilidade**: Sentry, analytics que o frontend comunica diretamente

#### **Nível 2 - Containers**: Detalha a infraestrutura frontend

- **SPA**: A aplicação Vue.js em si
- **Build System**: Vite, bundling, otimizações
- **Deploy/CDN**: Como a aplicação é distribuída (Vercel, Netlify)
- **Development Tools**: MSW para mocks, service workers para PWA

#### **Nível 3 - Componentes**: Arquitetura interna do frontend

- **Feature-Sliced Design**: Organização por domínios e camadas
- **Estado e Cache**: TanStack Query, Pinia para diferentes tipos de estado
- **Fluxo de Dados**: Como os dados fluem entre camadas e componentes

#### **Nível 4 - Código**: Padrões e componentes críticos

- **Design System**: shadcn/ui e componentes compostos
- **Composables/Hooks**: Lógica reutilizável e integração com APIs
- **Cache Strategy**: Implementação detalhada do gerenciamento de estado

Esta abordagem prioriza **aspectos específicos do frontend** como bundle optimization, cache strategies, component composition e user experience, ao invés de focar em infraestrutura de backend que não controlamos.

## Stack Tecnológico

### Frontend

- **Framework**: Vue.js 3 + Nuxt.js 3
- **Linguagem**: TypeScript
- **Arquitetura**: Feature-Sliced Design (FSD)
- **Estado Global**: Pinia
- **Estado Servidor**: TanStack Query (Vue Query)
- **UI Framework**: shadcn/ui (Design System)
- **Styling**: Tailwind CSS (através do shadcn/ui)
- **Tabelas**: TanStack Table + shadcn/ui
- **Formulários**: VeeValidate + Zod
- **HTTP Client**: $fetch (Nuxt nativo)
- **Testes UI**: Playwright
- **Testes Unit**: Vitest + Vue Test Utils
- **Build**: Vite

### APIs Externas Consumidas

- **API Principal**: Sistema Bits existente
- **Autenticação**: Sistema corporativo (SAML/OAuth)
- **Dados Colaboradores**: Sistema de gestão de pessoas
- **Mock/Dublês**: MSW para desenvolvimento local

### DevOps & Infraestrutura

- **Hospedagem**: CDN/Hosting estático (Vercel, Netlify)
- **Containerização**: Docker (para desenvolvimento)
- **CI/CD**: GitHub Actions
- **Monitoramento**:
  - Logs: Console + Sentry para erros
  - Analytics: Google Analytics/Plausible
  - Performance: Lighthouse CI
- **Segurança**:
  - SSL: HTTPS obrigatório
  - CSP: Content Security Policy
  - Sanitização: XSS protection

## Integrações Externas

### 1. Sistema de Autenticação Corporativo

- **Protocolo**: SAML 2.0 / OAuth 2.0
- **Fluxo**: SSO (Single Sign-On)
- **Fallback**: Autenticação local para desenvolvimento

### 2. API Principal do Bits (Consumida)

- **Endpoints Principais**:
  - `GET /api/employees` - Lista colaboradores
  - `POST /api/bits/assign` - Atribui bits
  - `GET /api/bits/history` - Histórico de bits
  - `GET /api/reports/bits` - Relatórios
- **Autenticação**: JWT Token via SSO corporativo
- **Rate Limiting**: Definido pela API existente
- **Desenvolvimento**: Mock/dublês via MSW

### 3. Sistema de Gestão de Pessoas

- **Finalidade**: Sincronização de dados de colaboradores
- **Frequência**: Real-time via webhooks + Sync diário
- **Dados**: Nome, cargo, departamento, gestor direto

### 4. Serviços de Desenvolvimento

- **Mock API**: MSW (Mock Service Worker) para simulação das APIs
- **Dados Mock**: Fixtures realísticas para desenvolvimento
- **Hot Reload**: Desenvolvimento ágil com mudanças em tempo real

## Decisões Arquiteturais (ADRs)

Para decisões detalhadas, consulte a pasta `/docs/adr/`:

- [ADR-001: Escolha do Framework Frontend](./adr/001-frontend-framework.md)
- [ADR-002: Estratégia de Autenticação](./adr/002-authentication-strategy.md)
- [ADR-003: Arquitetura de Cache](./adr/003-caching-architecture.md)
- [ADR-005: Feature-Sliced Design e shadcn/ui](./adr/005-feature-sliced-design.md)
- [ADR-006: TanStack Query e Ferramentas Frontend](./adr/006-frontend-tools.md)

## Padrões de Segurança (Frontend)

### Autenticação e Autorização

- **SSO Integrado**: Autenticação via sistema corporativo
- **Role-based Access Control (RBAC)**:
  - `gestor`: Pode atribuir bits à sua equipe
  - `rh`: Pode atribuir bits a qualquer colaborador
  - `admin`: Acesso completo + auditoria
- **Token JWT** gerenciado pelo sistema existente
- **Refresh automático** via TanStack Query

### Proteção de Dados (Frontend)

- **HTTPS obrigatório** para todas as comunicações
- **Input validation** via Zod em formulários
- **XSS Protection** via CSP headers e sanitização
- **CSRF Protection** via SameSite cookies
- **Armazenamento seguro**: LocalStorage apenas para dados não-sensíveis

## Performance e Escalabilidade (Frontend)

### Otimizações de Bundle

- **Code Splitting**: Rotas e componentes lazy-loaded
- **Tree Shaking**: Importação otimizada
- **Dynamic Imports**: Componentes carregados sob demanda
- **Asset Optimization**: Imagens e fonts otimizadas

### Cache Strategy

- **TanStack Query**: Cache inteligente de dados da API
- **Browser Cache**: Assets estáticos versionados
- **Service Worker**: Cache offline para funcionalidades críticas

### Monitoring Frontend

- **Performance**: Lighthouse CI nos deploys
- **Erros**: Sentry para monitoramento de erros
- **Analytics**: Métricas de uso e performance
- **Bundle Analysis**: Análise de tamanho do bundle

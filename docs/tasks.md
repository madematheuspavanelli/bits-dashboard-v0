# Cronograma de Execução - Bits Admin

> **Projeto**: Área Administrativa para gestão de moeda interna Bits  
> **Stack**: Vue 3 + TypeScript + Vite + Feature-Sliced Design  
> **Approach**: Desenvolvimento assistido por IA (LLM)  
> **Node.js**: v22+ LTS obrigatório  
> **Package Manager**: pnpm

## 📋 Resumo Executivo

**Objetivo**: Desenvolver SPA completa para gestão administrativa de Bits em ~4-6 semanas  
**Estratégia**: Fragmentar desenvolvimento em tarefas pequenas, específicas e executáveis por IA  
**Entrega**: MVP funcional conectado a APIs externas com autenticação SSO

## 🎯 Marcos Principais

| Marco                      | Prazo      | Entregáveis                                                |
| -------------------------- | ---------- | ---------------------------------------------------------- |
| **M1 - Setup Base**        | Semana 1   | Projeto inicializado, CI/CD, estrutura FSD                 |
| **M2 - Core Features**     | Semana 2-3 | Autenticação, listagem de funcionários, atribuição de bits |
| **M3 - Advanced Features** | Semana 4-5 | Relatórios, filtros avançados, histórico                   |
| **M4 - Production**        | Semana 6   | Deploy produção, testes E2E, documentação                  |

---

## 🚀 Fase 1: Setup e Fundação (Semana 1)

### 1.1 Inicialização do Projeto

**Prioridade**: Alta | **Estimativa**: 4h | **IA-friendly**: ✅

**Contexto**: Criar estrutura inicial Vue 3 + Vite com Feature-Sliced Design  
**Entradas**: ADRs, dev-guide.md, package.json template  
**Saídas**: Projeto executável com `pnpm dev`

**Tarefas específicas**:

- [x] Inicializar projeto Vite + Vue 3 + TypeScript
- [x] Configurar estrutura FSD (app, pages, widgets, features, entities, shared)
- [x] Setup Tailwind CSS + shadcn/ui base
- [x] Configurar ESLint + Prettier para Vue 3 + TS
- [x] Configurar Vitest para testes unitários

**Critérios de aceite**:

- ✅ `pnpm install && pnpm dev` funciona sem erros
- ✅ Estrutura de pastas FSD criada corretamente
- ✅ Linting passa sem warnings
- ✅ Hello World component renderiza

---

### 1.2 Setup de Roteamento e Layout Base

**Prioridade**: Alta | **Estimativa**: 3h | **IA-friendly**: ✅

**Contexto**: Configurar Vue Router + layout básico da aplicação  
**Entradas**: requirements.md (rotas necessárias)  
**Saídas**: Navegação funcional entre páginas

**Tarefas específicas**:

- [x] Instalar e configurar Vue Router 4
- [x] Criar layout base com navegação lateral
- [x] Configurar rotas: /dashboard, /employees, /bits, /reports
- [x] Implementar componente de navegação com shadcn/ui
- [x] Configurar rota 404 e redirects

**Critérios de aceite**:

- ✅ Navegação entre páginas funciona
- ✅ Layout responsivo (desktop + mobile)
- ✅ Active state nos links de navegação
- ✅ Rota não existente redireciona para 404

---

### 1.3 Setup de Estado e HTTP Client

**Prioridade**: Alta | **Estimativa**: 3h | **IA-friendly**: ✅

**Contexto**: Configurar Pinia + TanStack Query + HTTP client  
**Entradas**: api-documentation.md (contratos das APIs)  
**Saídas**: Cliente HTTP configurado com interceptors

**Tarefas específicas**:

- [x] Instalar Pinia + @tanstack/vue-query
- [x] Configurar store global (user auth state)
- [x] Configurar axios client com base URL e interceptors
- [x] Setup TanStack Query provider na app
- [x] Configurar variáveis de ambiente para APIs

**Critérios de aceite**:

- ✅ Pinia store acessível em qualquer componente
- ✅ TanStack Query DevTools funcionando
- ✅ HTTP client faz requests para APIs mock
- ✅ Environment variables carregam corretamente

---

### 1.4 Setup de Autenticação Mock

**Prioridade**: Alta | **Estimativa**: 4h | **IA-friendly**: ✅

**Contexto**: Implementar autenticação simulada para desenvolvimento  
**Entradas**: ADR-002 (estratégia de autenticação)  
**Saídas**: Login/logout funcional com usuários mock

**Tarefas específicas**:

- [x] Criar composable `useAuth()` com login/logout
- [x] Implementar store de autenticação com Pinia
- [x] Criar tela de login com formulário
- [x] Implementar middleware de rota para proteção
- [x] Configurar usuários mock (gestor, rh, visualizador)

**Critérios de aceite**:

- ✅ Login com credenciais mock funciona
- ✅ Rotas protegidas redirecionam para login
- ✅ Logout limpa estado e redireciona
- ✅ Diferentes perfis de usuário disponíveis

---

### 1.5 CI/CD Pipeline Básico

**Prioridade**: Média | **Estimativa**: 2h | **IA-friendly**: ✅

**Contexto**: Setup GitHub Actions para build, teste e deploy  
**Entradas**: dev-guide.md (configurações de build)  
**Saídas**: Pipeline automático funcionando

**Tarefas específicas**:

- [ ] Configurar GitHub Actions workflow
- [ ] Setup job de build e test
- [ ] Configurar deploy automático para Vercel
- [ ] Setup preview deployments em PRs

**Critérios de aceite**:

- Push para main dispara build e deploy
- PRs geram preview deployment
- Tests rodam automaticamente
- Deploy de produção funciona

---

## 🏗️ Fase 2: Features Core (Semanas 2-3)

### 2.1 Listagem de Funcionários

**Prioridade**: Alta | **Estimativa**: 6h | **IA-friendly**: ✅

**Contexto**: Implementar listagem completa com TanStack Table  
**Entradas**: api-documentation.md (API de funcionários)  
**Saídas**: Tabela funcional com busca, filtros e paginação

**Tarefas específicas**:

- [ ] Criar entity Employee com tipos TypeScript
- [ ] Implementar queries TanStack Query para API
- [ ] Desenvolver componente EmployeeTable com TanStack Table
- [ ] Adicionar busca global e filtros por departamento
- [ ] Implementar paginação server-side
- [ ] Configurar MSW mocks para desenvolvimento

**Critérios de aceite**:

- Tabela renderiza lista de funcionários
- Busca por nome funciona em tempo real
- Filtros por departamento aplicam corretamente
- Paginação navega entre páginas
- Loading states e error handling

---

### 2.2 Visualização de Perfil do Funcionário

**Prioridade**: Alta | **Estimativa**: 4h | **IA-friendly**: ✅

**Contexto**: Página detalhada do funcionário com histórico de bits  
**Entradas**: requirements.md (dados a exibir)  
**Saídas**: Página /employees/:id completa

**Tarefas específicas**:

- [ ] Criar página EmployeeDetail com parâmetros de rota
- [ ] Implementar widget EmployeeCard com foto e info básica
- [ ] Criar widget BitsHistory com timeline de transações
- [ ] Adicionar gráfico simples de bits mensais
- [ ] Implementar navegação breadcrumb

**Critérios de aceite**:

- Rota /employees/:id funciona corretamente
- Card do funcionário mostra informações completas
- Histórico de bits carrega e exibe cronologicamente
- Gráfico de bits mensais é visível
- Navegação de volta para lista funciona

---

### 2.3 Atribuição de Bits

**Prioridade**: Alta | **Estimativa**: 5h | **IA-friendly**: ✅

**Contexto**: Feature principal - formulário de atribuição de bits  
**Entradas**: requirements.md (regras de negócio)  
**Saídas**: Modal/página de atribuição funcional

**Tarefas específicas**:

- [ ] Criar feature AssignBits com formulário
- [ ] Implementar validações de quantidade e motivo
- [ ] Configurar mutation TanStack Query para API
- [ ] Adicionar confirmação antes de submeter
- [ ] Implementar feedback de sucesso/erro
- [ ] Aplicar validações de permissão por perfil

**Critérios de aceite**:

- Formulário valida campos obrigatórios
- Submissão chama API corretamente
- Success feedback aparece após atribuição
- Error handling mostra mensagens claras
- Permissões respeitam perfil do usuário

---

### 2.4 Dashboard Principal

**Prioridade**: Média | **Estimativa**: 4h | **IA-friendly**: ✅

**Contexto**: Página inicial com resumo e métricas  
**Entradas**: requirements.md (KPIs a exibir)  
**Saídas**: Dashboard com cards de métricas

**Tarefas específicas**:

- [ ] Criar widget DashboardMetrics com cards
- [ ] Implementar widget RecentActivity
- [ ] Adicionar widget TopPerformers
- [ ] Configurar queries para métricas da API
- [ ] Implementar skeleton loading para cada widget

**Critérios de aceite**:

- Cards de métricas carregam dados reais
- Lista de atividades recentes funciona
- Top performers aparece corretamente
- Loading states são exibidos adequadamente
- Layout responsivo em mobile

---

## 📊 Fase 3: Features Avançadas (Semanas 4-5)

### 3.1 Sistema de Relatórios

**Prioridade**: Média | **Estimativa**: 6h | **IA-friendly**: ⚠️

**Contexto**: Página de relatórios com filtros e exportação  
**Entradas**: requirements.md (tipos de relatório)  
**Saídas**: Página /reports funcional

**Tarefas específicas**:

- [ ] Criar página Reports com filtros de período
- [ ] Implementar relatório de bits atribuídos
- [ ] Adicionar relatório por departamento
- [ ] Configurar exportação para CSV
- [ ] Implementar gráficos com bibliotecas Vue

**Critérios de aceite**:

- Filtros de data aplicam corretamente
- Relatórios carregam dados filtrados
- Exportação CSV funciona
- Gráficos renderizam sem erros

---

### 3.2 Sistema de Busca Avançada

**Prioridade**: Baixa | **Estimativa**: 4h | **IA-friendly**: ✅

**Contexto**: Melhorar busca com filtros combinados  
**Entradas**: Feedback de uso da busca básica  
**Saídas**: Busca com múltiplos filtros

**Tarefas específicas**:

- [ ] Criar componente AdvancedSearch
- [ ] Implementar filtros por cargo, manager, período
- [ ] Adicionar salvamento de filtros favoritos
- [ ] Configurar URL state para filtros

**Critérios de aceite**:

- Múltiplos filtros funcionam em conjunto
- Filtros salvos persistem na sessão
- URL reflete estado dos filtros
- Performance não degrada com filtros complexos

---

### 3.3 Gestão de Perfis de Usuário

**Prioridade**: Baixa | **Estimativa**: 3h | **IA-friendly**: ✅

**Contexto**: Página de configurações do usuário  
**Entradas**: requirements.md (dados editáveis)  
**Saídas**: Página /profile funcional

**Tarefas específicas**:

- [ ] Criar página Profile com formulário
- [ ] Implementar edição de preferências
- [ ] Adicionar troca de tema (dark/light)
- [ ] Configurar notificações via email

**Critérios de aceite**:

- Formulário salva alterações
- Tema persiste entre sessões
- Preferências são aplicadas

---

## 🎯 Fase 4: Produção e Refinamentos (Semana 6)

### 4.1 Integração SSO Real

**Prioridade**: Alta | **Estimativa**: 4h | **IA-friendly**: ⚠️

**Contexto**: Substituir auth mock por SSO corporativo  
**Entradas**: ADR-002, credenciais SSO  
**Saídas**: Autenticação real funcionando

**Tarefas específicas**:

- [ ] Configurar provider SAML real
- [ ] Implementar callback de autenticação
- [ ] Testar fluxo completo de login/logout
- [ ] Configurar refresh de token

**Critérios de aceite**:

- Login via SSO corporativo funciona
- Tokens são renovados automaticamente
- Logout invalida sessão corretamente

---

### 4.2 Testes E2E Críticos

**Prioridade**: Alta | **Estimativa**: 5h | **IA-friendly**: ✅

**Contexto**: Cobertura de testes para fluxos principais  
**Entradas**: Fluxos de usuário documentados  
**Saídas**: Suite de testes E2E passando

**Tarefas específicas**:

- [ ] Configurar Playwright
- [ ] Criar testes para fluxo de login
- [ ] Testar atribuição de bits end-to-end
- [ ] Testar busca e filtros de funcionários
- [ ] Configurar CI para rodar testes E2E

**Critérios de aceite**:

- Todos os testes E2E passam localmente
- CI roda testes automaticamente
- Cobertura dos fluxos críticos

---

### 4.3 Performance e Otimização

**Prioridade**: Média | **Estimativa**: 3h | **IA-friendly**: ✅

**Contexto**: Otimizar bundle e performance  
**Entradas**: Métricas de performance do Vercel  
**Saídas**: App otimizada para produção

**Tarefas específicas**:

- [ ] Analisar tamanho do bundle
- [ ] Implementar code splitting por rota
- [ ] Otimizar imagens e assets
- [ ] Configurar service worker para cache
- [ ] Validar Core Web Vitals

**Critérios de aceite**:

- Bundle size < 500KB gzipped
- First Content Paint < 1.5s
- Time to Interactive < 3s
- Core Web Vitals "Good"

---

### 4.4 Deploy Produção

**Prioridade**: Alta | **Estimativa**: 2h | **IA-friendly**: ✅

**Contexto**: Deploy final com domínio e monitoramento  
**Entradas**: Configurações de produção  
**Saídas**: App rodando em produção

**Tarefas específicas**:

- [ ] Configurar domínio personalizado
- [ ] Setup variáveis de produção
- [ ] Configurar Sentry para error tracking
- [ ] Validar todas as APIs estão funcionando
- [ ] Documentar processo de deploy

**Critérios de aceite**:

- App acessível via domínio personalizado
- Todas as funcionalidades funcionam
- Error tracking configurado
- Processo de deploy documentado

---

## 🔧 Configuração de IA-Assisted Development

### Prompt Templates Recomendados

#### Para Setup de Projeto:

```
Contexto: Estou criando uma aplicação Vue 3 + TypeScript + Vite para gestão administrativa de moeda interna chamada "Bits". Use Feature-Sliced Design.

Tarefa: [Tarefa específica da lista acima]

Entradas:
- Stack: Vue 3, TypeScript, Vite, Vue Router, Pinia, TanStack Query
- UI: shadcn/ui + Tailwind CSS
- Node.js: v22+ LTS obrigatório
- Package manager: pnpm

Entregue:
1. Código TypeScript tipado
2. Configurações necessárias
3. Comandos para testar

Restrições:
- Não usar Nuxt.js (Vue 3 puro)
- Seguir estrutura FSD rigorosamente
- TypeScript strict mode
```

#### Para Features:

```
Contexto: Aplicação Vue 3 administrativa de Bits com Feature-Sliced Design já configurada.

Feature: [Feature específica]

Arquitetura FSD:
- entities/: Modelos de domínio e types
- features/: Lógica de negócio isolada
- widgets/: Componentes complexos
- shared/ui: shadcn/ui components

Stack:
- Estado: Pinia + TanStack Query
- UI: shadcn/ui + Tailwind
- HTTP: Axios client configurado

API Mock: Usar MSW para dados de desenvolvimento

Entregue código completo, tipado e testável.
```

### Ferramentas de Suporte

**Code Generation**:

- GitHub Copilot para boilerplate
- Cursor/Claude para features completas
- ChatGPT para troubleshooting

**Validação**:

- TypeScript compiler para type checking
- Vitest para testes unitários
- Playwright para E2E

**Quality Gates**:

- ESLint passa sem erros
- TypeScript compila sem warnings
- Testes unitários cobrem casos principais
- Build produção gera sem erros

---

## 📈 Métricas de Sucesso

### Técnicas

- [ ] **Bundle Size**: < 500KB gzipped
- [ ] **Build Time**: < 30 segundos
- [ ] **Test Coverage**: > 80% linhas críticas
- [ ] **TypeScript**: 0 `any` types em produção
- [ ] **Performance**: Core Web Vitals "Good"

### Funcionais

- [ ] **Features Core**: 100% funcionais
- [ ] **Autenticação**: SSO integrado
- [ ] **APIs**: Todas conectadas
- [ ] **Mobile**: Responsivo completo
- [ ] **Error Handling**: Graceful em todas as telas

### Processo

- [ ] **Documentação**: Atualizada e completa
- [ ] **Deploy**: Automatizado e confiável
- [ ] **Monitoring**: Sentry configurado
- [ ] **CI/CD**: Pipeline verde
- [ ] **Handover**: Equipe pode manter

---

## 🚨 Riscos e Mitigações

| Risco                       | Probabilidade | Impacto | Mitigação                      |
| --------------------------- | ------------- | ------- | ------------------------------ |
| **APIs externas instáveis** | Média         | Alto    | MSW mocks robustos, fallbacks  |
| **Complexidade FSD**        | Baixa         | Médio   | Documentação clara, exemplos   |
| **Performance issues**      | Baixa         | Médio   | Code splitting, lazy loading   |
| **SSO integration**         | Média         | Alto    | Mock funcionando, suporte IT   |
| **Scope creep**             | Alta          | Médio   | MVP bem definido, priorizações |

---

## 📞 Pontos de Contato

- **Product Owner**: Validação de requisitos e prioridades
- **DevOps**: Deploy, domínios, variáveis de ambiente
- **IT Security**: Integração SSO, permissões
- **API Teams**: Contratos, environment endpoints
- **QA**: Testes de aceitação, validação

---

**Última atualização**: 25 de Setembro, 2025  
**Próxima revisão**: Após conclusão da Fase 1

# Documentação - Bits Área Administrativa

## 🎯 Visão do Produto

Aplicação frontend para facilitar o controle e atribuição da moeda interna "Bits" por gestores e RH, integrando-se com as APIs corporativas existentes.

### Usuários Principais

- **Gestores**: Atribuem bits aos colaboradores de sua equipe por desempenho
- **RH**: Distribuem bits em eventos corporativos e campanhas
- **Admins**: Monitoram uso e auditam distribuições

### Principais Funcionalidades

- ✅ Atribuição individual e em lote de bits
- ✅ Histórico completo e auditável de transações
- ✅ Relatórios gerenciais e dashboards
- ✅ Interface responsiva (desktop/mobile)
- ✅ Integração SSO corporativa

---

## 📋 Índice da Documentação

### 🎯 Visão e Estratégia

- [**Requisitos**](./requirements.md) - Requisitos funcionais, não-funcionais e casos de uso detalhados

### 🏗️ Arquitetura e Design

- [**Arquitetura**](./architecture.md) - Diagramas C4, stack tecnológico e integrações
- [**APIs Externas**](./api-documentation.md) - Contratos das APIs que consumimos
- [**Decisões Arquiteturais (ADRs)**](./adr/README.md) - Registro de decisões importantes
  - [ADR-001: Frontend Framework](./adr/001-frontend-framework.md)
  - [ADR-002: Estratégia de Autenticação](./adr/002-authentication-strategy.md)
  - [ADR-003: Cache Frontend](./adr/003-caching-architecture.md)
  - [ADR-005: Feature-Sliced Design](./adr/005-feature-sliced-design.md)
  - [ADR-006: TanStack Tools](./adr/006-frontend-tools.md)

### 👨‍💻 Desenvolvimento

- [**Guia de Desenvolvimento**](./dev-guide.md) - Setup, convenções, padrões e workflows

### 🚀 Operações

- [**Operações**](./operations.md) - Deploy, monitoramento, troubleshooting e runbooks
- [**Guia do Usuário**](./user-guide.md) - Manual para usuários finais

### 📚 Referência

- [**Glossário**](./glossary.md) - Definições de termos técnicos e de negócio

## 🚀 Início Rápido

### Para Desenvolvedores

1. Estude a [Arquitetura](./architecture.md) e [ADRs](./adr/README.md) para entender decisões técnicas
2. Configure ambiente seguindo o [Guia de Desenvolvimento](./dev-guide.md)
3. Consulte [APIs Externas](./api-documentation.md) para entender integrações
4. Revise [Requisitos](./requirements.md) para funcionalidades específicas

### Para Product Managers

1. Entenda o escopo e funcionalidades nos [Requisitos](./requirements.md)
2. Veja como usuários interagem no [Guia do Usuário](./user-guide.md)
3. Consulte [Operações](./operations.md) para deployment e monitoramento

### Para DevOps/SRE

1. [Arquitetura](./architecture.md) - Compreenda stack e integrações
2. [Operações](./operations.md) - Procedures de deploy e monitoramento
3. [ADRs](./adr/README.md) - Contexto das decisões técnicas

4. [Arquitetura](./architecture.md) - Componentes e infraestrutura
5. [Operações](./operations.md) - Deploy, monitoramento e troubleshooting
6. [ADRs](./adr/README.md) - Contexto das decisões técnicas

### Para Integradores

1. [Arquitetura](./architecture.md) - Visão de integrações
2. [API Documentation](./api-documentation.md) - Especificação completa das APIs

## 🏗️ Arquitetura Resumida

```mermaid
C4Context
    title Sistema Bits Admin - Visão Geral

    Person(user, "Usuários", "Gestores, RH, Admins")
    System(bits_admin, "Bits Admin", "Área administrativa")
    System_Ext(bits_api, "Bits API", "Sistema principal")
    System_Ext(corporate_auth, "Auth Corporativo", "SSO")

    Rel(user, bits_admin, "Utiliza")
    Rel(bits_admin, bits_api, "Consome APIs")
    Rel(bits_admin, corporate_auth, "Autentica")
```

## 🔧 Stack Tecnológico

### Frontend

- **Framework**: Vue 3 + Nuxt 3
- **Linguagem**: TypeScript
- **UI**: shadcn/ui + Tailwind CSS
- **Estado**: Pinia + TanStack Query
- **Testes**: Playwright (E2E) + Vitest (Unit)
- **Deploy**: Vercel
- **Monitoramento**: Sentry + Vercel Analytics

### APIs Externas Consumidas

- **Bits API**: Sistema principal de gestão de moeda interna
- **HR API**: Dados de funcionários e estrutura organizacional
- **SSO Provider**: Autenticação SAML corporativa

### DevOps

- **Deploy**: Vercel
- **CI/CD**: GitHub Actions + Vercel
- **Monitoring**: Sentry + Vercel Analytics

## 📊 Métricas do Projeto

### Funcionalidades Principais

- ✅ **Autenticação SSO**: SAML + JWT com MFA
- ✅ **Gestão de Usuários**: Listagem, busca e hierarquia
- ✅ **Atribuição de Bits**: Individual e em lote
- ✅ **Histórico e Auditoria**: Logs imutáveis e rastreabilidade
- ✅ **Relatórios**: Dashboard e exportação
- ✅ **Notificações**: Email e alertas

### Requisitos Não-Funcionais

- **Performance**: < 2s response time
- **Disponibilidade**: 99.5% uptime
- **Segurança**: RBAC + audit logs
- **Escalabilidade**: 500+ usuários simultâneos

## 🔄 Processo de Desenvolvimento

### Git Workflow

```
main (production) ←── release/v1.x.x ←── develop ←── feature/new-feature
                  ↖                              ↗
                   hotfix/urgent-fix ←── ← ← ← ← ←
```

### Pipeline CI/CD

1. **Code Quality**: Tests, linting, type-checking
2. **Security**: SAST, dependency scanning
3. **Build**: Production-ready artifacts
4. **Deploy**: Blue-green deployment with rollback

### Ambientes

- **Development**: `develop` branch → Auto-deploy
- **Staging**: `main` branch → Manual approval
- **Production**: `main` branch → Change window + approval

## 📈 Roadmap

### Q4 2025

- [ ] Launch MVP com funcionalidades principais
- [ ] Integração completa com sistema corporativo
- [ ] Dashboard básico de métricas

### Q1 2026

- [ ] Relatórios avançados e BI
- [ ] Notificações push e configuráveis
- [ ] API pública para integrações

### Q2 2026

- [ ] Mobile app companion
- [ ] Analytics avançados
- [ ] Automações baseadas em regras

## 🤝 Contribuindo

### Como Contribuir

1. Leia o [Guia de Desenvolvimento](./dev-guide.md)
2. Escolha uma issue ou crie uma nova
3. Faça fork e crie uma feature branch
4. Implemente seguindo os padrões
5. Adicione testes e documentação
6. Abra um Pull Request

### Code Review

- **Automated**: Tests + linting passando
- **Manual**: 2 aprovações (1 senior + 1 tech lead)
- **Security**: Review obrigatório para mudanças de auth/authorization

## 📞 Suporte e Contatos

### Equipe de Desenvolvimento

- **Tech Lead**: tech-lead@company.com
- **Senior Engineers**: dev-team@company.com
- **DevOps**: devops@company.com

### Canais de Comunicação

- **Slack**: `#bits-admin-dev` (desenvolvimento)
- **Slack**: `#bits-admin-alerts` (alertas e incidentes)
- **Email**: bits-admin-team@company.com

### Reportar Issues

- **Bugs**: GitHub Issues com template
- **Features**: GitHub Discussions
- **Segurança**: security@company.com (privado)

## 🏷️ Versionamento

Este projeto segue [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

**Versão Atual**: v1.0.0

## 📄 Licença

Proprietary - © 2025 Company Name. Todos os direitos reservados.

---

## 🔍 Navegação Rápida

| Documento                             | Descrição               | Público-Alvo           |
| ------------------------------------- | ----------------------- | ---------------------- |
| [Product Vision](./product-vision.md) | Visão e objetivos       | PMs, Stakeholders      |
| [Requirements](./requirements.md)     | Especificação detalhada | Devs, PMs, QA          |
| [Architecture](./architecture.md)     | Design técnico          | Devs, Arquitetos       |
| [Dev Guide](./dev-guide.md)           | Manual do desenvolvedor | Developers             |
| [API Docs](./api-documentation.md)    | Especificação de APIs   | Devs, Integradores     |
| [Operations](./operations.md)         | Guia operacional        | DevOps, SRE            |
| [User Guide](./user-guide.md)         | Manual do usuário       | End Users              |
| [ADRs](./adr/README.md)               | Decisões arquiteturais  | Arquitetos, Tech Leads |
| [Glossary](./glossary.md)             | Definições e termos     | Todos                  |

**📚 Documentação sempre atualizada** | **🤖 Última atualização**: 2025-09-24

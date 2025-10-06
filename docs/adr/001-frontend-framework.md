# ADR-001: Escolha do Framework Frontend

## Status

- Status: ✅ Aceito
- Decidido em: 2025-09-24
- Decidido por: Equipe de Desenvolvimento

## Contexto

Para o desenvolvimento da área administrativa do sistema Bits, precisávamos escolher um framework frontend moderno que atendesse aos seguintes requisitos:

- **Performance**: Interface responsiva para gestores e RH
- **Produtividade**: Desenvolvimento rápido com boa DX
- **Manutenibilidade**: Código limpo e fácil de manter
- **Ecosistema**: Boas opções de bibliotecas e componentes
- **Curva de aprendizado**: Time com experiência prévia
- **Compatibilidade**: Integração com APIs REST existentes
- **SSR/SPA**: Flexibilidade entre renderização client e server-side

## Decisão

**Escolhemos Vue.js 3 com Vite** como stack principal para o frontend.

### Justificativas:

- **Vue 3**: Framework reativo moderno com Composition API
- **Vite**: Build tool ultra-rápido com HMR otimizado
- **Vue Router**: Roteamento oficial para SPA
- **TypeScript**: Type safety integrado ao desenvolvimento
- **SEO**: Server-side rendering quando necessário
- **Bundle Size**: Tree-shaking e code-splitting otimizados

## Alternativas Consideradas

### React + Next.js

**Rejeitada por:**

- Time tem mais experiência com Vue
- Ecosystem de componentes Vue mais adequado para admin panels
- Curva de aprendizado do React seria maior

### Angular

**Rejeitada por:**

- Overhead desnecessário para o escopo do projeto
- Curva de aprendizado muito íngreme
- Bundle size maior

### Vue.js puro (sem meta-framework)

**Rejeitada por:**

- Perda dos benefícios de SSR
- Configuração manual complexa (Vite, Router, etc.)
- Menos otimizações out-of-the-box

## Consequências

### Positivas

- **Produtividade alta**: Vue 3 + Vite oferecem DX excepcional
- **Performance**: Vue 3 é otimizado por design + Vite build rápido
- **Flexibilidade**: SPA puro é simples e direto ao ponto
- **Maintainability**: Estrutura Feature-Sliced Design padronizada
- **Developer Experience**: HMR instantâneo, TypeScript nativo

### Negativas

- **Setup manual**: Configuração manual de roteamento e build
- **Bundle optimization**: Necessário configurar code splitting manualmente
- **SEO limitations**: SPA puro tem limitações de SEO (não relevante para admin)

### Neutras

- **Migration path**: Fácil evolução incremental
- **Community**: Comunidade ativa mas menor que React
- **Hiring**: Pool de desenvolvedores Vue menor que React

## Notas de Implementação

### Stack Técnico Complementar:

- **Estado**: Pinia (store oficial Vue 3)
- **UI Framework**: Vuetify 3 ou PrimeVue
- **Forms**: VeeValidate + Yup validation
- **HTTP**: Axios ou fetch nativo
- **Build**: Vite + plugins específicos
- **Dev Tools**: Vue DevTools + Vite DevTools
- **Testing**: Vitest + Vue Test Utils

### Configurações Essenciais:

- TypeScript ativado por padrão
- Auto-imports configurado
- SSR habilitado para SEO
- PWA module para funcionalidades offline (futuro)

## Links Relacionados

- [Vue.js 3 Documentation](https://vuejs.org/)
- [Vite Documentation](https://vitejs.dev/)
- [Vue Router Documentation](https://router.vuejs.org/)
- [Spike: Comparação de Frameworks](link-interno-spike)
- [RFC: Frontend Architecture](link-interno-rfc)

# Architecture Decision Records (ADRs)

Os Architecture Decision Records (ADRs) documentam as decisões arquiteturais importantes tomadas durante o desenvolvimento do projeto Bits Admin. Cada ADR captura uma decisão significativa, seu contexto, alternativas consideradas e consequências.

## Índice de ADRs

| ADR                                     | Título                             | Status    | Data       |
| --------------------------------------- | ---------------------------------- | --------- | ---------- |
| [001](./001-frontend-framework.md)      | Escolha do Framework Frontend      | ✅ Aceito | 2025-09-24 |
| [002](./002-authentication-strategy.md) | Estratégia de Autenticação         | ✅ Aceito | 2025-09-24 |
| [003](./003-caching-architecture.md)    | Arquitetura de Cache               | ✅ Aceito | 2025-09-24 |
| [004](./004-audit-logging.md)           | Logs e Monitoramento Frontend      | ✅ Aceito | 2025-09-24 |
| [005](./005-feature-sliced-design.md)   | Feature-Sliced Design e UI         | ✅ Aceito | 2025-09-24 |
| [006](./006-frontend-tools.md)          | TanStack Query, Table e Playwright | ✅ Aceito | 2025-09-25 |

## Template para Novos ADRs

Utilize o template abaixo para criar novos ADRs:

```markdown
# ADR-XXX: [Título da Decisão]

## Status

- Status: [Proposto/Aceito/Rejeitado/Depreciado/Superseded by ADR-XXX]
- Decidido em: YYYY-MM-DD
- Decidido por: [Nome/Equipe]

## Contexto

Descreva o contexto e o problema que motivou a decisão. Inclua:

- Situação atual
- Forças em tensão
- Restrições relevantes

## Decisão

Descreva claramente a decisão tomada, incluindo:

- O que foi decidido
- Por que essa opção foi escolhida
- Como será implementada

## Alternativas Consideradas

Liste e analise brevemente as principais alternativas:

- Alternativa 1: [breve descrição e motivo da rejeição]
- Alternativa 2: [breve descrição e motivo da rejeição]

## Consequências

### Positivas

- Lista de benefícios esperados

### Negativas

- Lista de desvantagens ou custos
- Riscos identificados

### Neutras

- Mudanças necessárias
- Impactos na equipe/processo

## Notas de Implementação

- Passos específicos necessários
- Dependências
- Cronograma (se aplicável)

## Links Relacionados

- Links para RFCs, documentos de design, ou outros ADRs
- Pull requests relevantes
- Discussões no Slack/Teams
```

## Diretrizes para ADRs

### Quando criar um ADR

- Decisões que impactam a arquitetura geral
- Escolhas de tecnologia significativas
- Mudanças que afetam múltiplas equipes
- Decisões com consequências de longo prazo
- Padrões e convenções importantes

### Como escrever bons ADRs

1. **Seja conciso**: Foque no essencial
2. **Seja específico**: Evite generalidades
3. **Capture o contexto**: Explique o "por quê"
4. **Considere alternativas**: Mostre que avaliou opções
5. **Seja honesto sobre trade-offs**: Inclua consequências negativas
6. **Mantenha atualizado**: Revise quando necessário

### Processo de aprovação

1. Criar ADR em draft (status: Proposto)
2. Revisar com equipe técnica
3. Discussão e refinamento
4. Aprovação e mudança de status para Aceito
5. Comunicação para stakeholders

## Status dos ADRs

- **Proposto**: Em discussão, ainda não implementado
- **Aceito**: Aprovado e sendo/foi implementado
- **Rejeitado**: Considerado mas não aprovado
- **Depreciado**: Não mais relevante
- **Superseded**: Substituído por outro ADR

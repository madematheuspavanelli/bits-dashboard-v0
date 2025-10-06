# Requisitos - Bits Área Administrativa

Este documento detalha os requisitos funcionais e não-funcionais do sistema de área administrativa de Bits, incluindo casos de uso, regras de negócio e critérios de aceitação.

## Índice

- [Visão Geral](#visão-geral)
- [Personas e Usuários](#personas-e-usuários)
- [Requisitos Funcionais](#requisitos-funcionais)
- [Requisitos Não Funcionais](#requisitos-não-funcionais)
- [Casos de Uso](#casos-de-uso)
- [Regras de Negócio](#regras-de-negócio)
- [Critérios de Aceitação](#critérios-de-aceitação)

## Visão Geral

A Área Administrativa de Bits é uma aplicação web frontend que consome APIs existentes para permitir que gestores e profissionais de RH gerenciem a distribuição da moeda interna "Bits" de forma controlada, auditável e eficiente.

### Objetivos do Sistema

- **Interface Intuitiva**: UI/UX otimizada para operações frequentes
- **Performance**: Respostas rápidas e cache inteligente de dados
- **Responsividade**: Funciona em desktop, tablet e mobile
- **Offline-First**: Funcionalidades essenciais disponíveis offline
- **Accessibility**: Interface acessível (WCAG 2.1 AA)
- **Observabilidade**: Monitoramento de erros e performance

## Personas e Usuários

### 1. Gestor de Equipe

**Perfil**: Líder direto de colaboradores

- **Responsabilidades**: Premiar colaboradores da sua equipe
- **Limitações**: Apenas equipe direta
- **Volume**: ~10-50 colaboradores por gestor
- **Frequência**: Semanal/mensal

### 2. Profissional de RH

**Perfil**: Especialista em Recursos Humanos

- **Responsabilidades**: Distribuição em eventos, campanhas, onboarding
- **Limitações**: Todos os colaboradores da empresa
- **Volume**: Todos os colaboradores
- **Frequência**: Diária (eventos) + mensal (campanhas)

### 3. Administrador do Sistema

**Perfil**: Administrador técnico ou de negócio

- **Responsabilidades**: Monitoramento, auditoria, configuração
- **Limitações**: Acesso total
- **Volume**: Visualização de todos os dados
- **Frequência**: Conforme necessário

## Requisitos Funcionais

### RF001: Autenticação via SSO

**Prioridade**: Alta | **Complexidade**: Baixa

#### Descrição

O sistema deve integrar com o SSO corporativo existente para autenticação de usuários.

#### Critérios de Aceitação

- [ ] Login via sistema SSO corporativo
- [ ] Redirecionamento automático se não autenticado
- [ ] Gerenciamento de tokens JWT
- [ ] Refresh automático de tokens
- [ ] Logout com limpeza de sessão
- [ ] Fallback para modo de desenvolvimento

### RF002: Interface de Colaboradores

**Prioridade**: Alta | **Complexidade**: Média

#### Descrição

Interface responsiva para visualizar, buscar e filtrar colaboradores usando TanStack Table.

#### Critérios de Aceitação

- [ ] Tabela com paginação server-side
- [ ] Busca em tempo real (debounced)
- [ ] Filtros por departamento, cargo, gestor
- [ ] Ordenação por múltiplas colunas
- [ ] Visualização em cards (mobile) e tabela (desktop)
- [ ] Cache inteligente com TanStack Query
- [ ] Loading skeletons durante carregamento
- [ ] Tratamento de estados de erro

#### Casos de Uso

```mermaid
graph TD
    A[Usuário acessa lista] --> B{Filtrar por?}
    B -->|Nome| C[Buscar por nome]
    B -->|Departamento| D[Filtrar departamento]
    B -->|Cargo| E[Filtrar cargo]
    C --> F[Atualizar tabela]
    D --> F
    E --> F
    F --> G[Cache resultado]
    E --> F
    F --> G[Selecionar colaborador]
    G --> H[Visualizar perfil]
```

### RF003: Atribuição de Bits

**Prioridade**: Alta | **Complexidade**: Média

#### Descrição

Funcionalidade principal para atribuir bits a colaboradores com validações e auditoria.

#### Critérios de Aceitação

- [ ] Formulário de atribuição com validações em tempo real
- [ ] Seleção de colaborador via autocomplete
- [ ] Campo quantidade (números inteiros positivos)
- [ ] Campo motivo/justificativa (obrigatório, min 10 chars)
- [ ] Validação de limites por role e período
- [ ] Confirmação antes da submissão
- [ ] Feedback visual de sucesso/erro
- [ ] Log automático de auditoria

#### Limites por Role

- **Gestor**: Máx 500 bits/colaborador/mês, apenas equipe direta
- **RH**: Máx 1000 bits/colaborador/mês, todos colaboradores
- **Admin**: Sem limites (com justificativa obrigatória acima de 1000)

### RF004: Atribuição em Lote

**Prioridade**: Média | **Complexidade**: Alta

#### Descrição

Permite distribuir bits para múltiplos colaboradores simultaneamente.

#### Critérios de Aceitação

- [ ] Upload de arquivo CSV com template pré-definido
- [ ] Validação de dados em lote antes da execução
- [ ] Preview das operações antes da confirmação
- [ ] Execução transacional (tudo ou nada)
- [ ] Relatório de erros detalhado
- [ ] Progress bar para operações grandes
- [ ] Rollback automático em caso de falha

#### Template CSV

```csv
employee_email,amount,reason
joao.silva@company.com,100,Excellent Q3 performance
maria.santos@company.com,150,Project leadership
```

### RF005: Histórico e Consultas

**Prioridade**: Alta | **Complexidade**: Média

#### Descrição

Visualização do histórico de atribuições com filtros avançados.

#### Critérios de Aceitação

- [ ] Histórico paginado com ordenação por data
- [ ] Filtros: período, colaborador, gestor, motivo
- [ ] Busca textual no histórico
- [ ] Visualização de detalhes da transação
- [ ] Timeline de atividades por colaborador
- [ ] Exportação dos resultados (CSV/PDF)

### RF006: Relatórios e Analytics

**Prioridade**: Alta | **Complexidade**: Alta

#### Descrição

Dashboard com métricas e relatórios gerenciais sobre distribuição de bits.

#### Critérios de Aceitação

- [ ] Dashboard com KPIs principais
- [ ] Relatório de bits por período/departamento
- [ ] Top colaboradores mais premiados
- [ ] Gestores mais ativos na distribuição
- [ ] Análise de tendências (gráficos)
- [ ] Exportação de relatórios
- [ ] Agendamento de relatórios automáticos

#### Métricas do Dashboard

```mermaid
graph LR
    A[Dashboard] --> B[Total Bits Distribuídos]
    A --> C[Colaboradores Premiados]
    A --> D[Gestores Ativos]
    A --> E[Média por Colaborador]
    A --> F[Trend Mensal]
    A --> G[Top Departamentos]
```

### RF007: Auditoria e Logs

**Prioridade**: Alta | **Complexidade**: Média

#### Descrição

Sistema de auditoria completa para todas as operações realizadas.

#### Critérios de Aceitação

- [ ] Log de todas as ações dos usuários
- [ ] Visualização de trilha de auditoria
- [ ] Filtros por usuário, ação, período
- [ ] Detalhes completos de cada operação
- [ ] Alerta para atividades suspeitas
- [ ] Retenção de logs por 7 anos
- [ ] Exportação de logs para compliance

### RF008: Notificações

**Prioridade**: Baixa | **Complexidade**: Média

#### Descrição

Sistema de notificações para informar usuários sobre eventos relevantes.

#### Critérios de Aceitação

- [ ] Notificação por email para colaborador premiado
- [ ] Digest semanal para gestores (resumo de atividades)
- [ ] Alertas para administradores (limites, anomalias)
- [ ] Configuração de preferências de notificação
- [ ] Template personalizável de emails
- [ ] Histórico de notificações enviadas

## Requisitos Não Funcionais

### RNF001: Performance

- **Response Time**: < 2s para todas as operações
- **Throughput**: Suporte a 100 operações simultâneas
- **Load Time**: Primeira página < 3s
- **Database**: Queries < 500ms (95th percentile)

### RNF002: Segurança

- **Autenticação**: SSO obrigatório + MFA para admins
- **Autorização**: RBAC com princípio de menor privilégio
- **Comunicação**: TLS 1.3 obrigatório
- **Dados**: Criptografia at-rest para dados sensíveis
- **Auditoria**: Log imutável de todas as operações

### RNF003: Disponibilidade

- **Uptime**: 99.5% (máx 3.6h downtime/mês)
- **Recovery Time**: < 15 minutos para falhas
- **Backup**: Backup diário com retenção de 30 dias
- **Disaster Recovery**: RTO < 4h, RPO < 1h

### RNF004: Escalabilidade

- **Usuários**: Suporte a 500 usuários simultâneos
- **Dados**: 10M+ registros de histórico
- **Growth**: 100% crescimento anual sem degradação
- **Horizontal Scaling**: Auto-scaling baseado em métricas

### RNF005: Usabilidade

- **Interface**: Responsiva (desktop/tablet/mobile)
- **Acessibilidade**: WCAG 2.1 AA compliance
- **Navegadores**: Chrome 90+, Firefox 88+, Safari 14+
- **Learning Curve**: < 30min para usuário básico

### RNF006: Compatibilidade

- **APIs**: REST APIs compatíveis com OpenAPI 3.0
- **Integração**: Webhook support para eventos
- **Export**: CSV, PDF, Excel para relatórios
- **Import**: CSV para operações em lote

## Casos de Uso

### UC001: Atribuir Bits Individual

**Ator**: Gestor/RH  
**Objetivo**: Atribuir bits a um colaborador específico

**Fluxo Principal**:

1. Usuário faz login no sistema
2. Acessa a funcionalidade "Atribuir Bits"
3. Busca e seleciona o colaborador desejado
4. Informa quantidade de bits e motivo
5. Sistema valida limites e permissões
6. Usuário confirma a operação
7. Sistema processa e confirma sucesso
8. Sistema envia notificação ao colaborador
9. Sistema registra log de auditoria

**Fluxos Alternativos**:

- 5a. Limite excedido → Mostra erro e sugere valor máximo
- 5b. Colaborador inválido → Mostra erro de validação
- 7a. Falha na API → Mostra erro e permite retry

### UC002: Gerar Relatório Mensal

**Ator**: RH/Admin  
**Objetivo**: Gerar relatório de distribuição de bits do mês

**Fluxo Principal**:

1. Usuário acessa área de relatórios
2. Seleciona tipo "Relatório Mensal"
3. Define período e filtros
4. Sistema processa dados (pode demorar)
5. Sistema gera relatório em PDF/Excel
6. Usuário baixa o arquivo
7. Sistema registra geração do relatório

**Fluxos Alternativos**:

- 4a. Processamento longo → Mostra progress e permite background
- 5a. Erro na geração → Mostra erro e permite retry

## Regras de Negócio

### RN001: Limites de Atribuição

- Gestores podem atribuir no máximo 500 bits por colaborador por mês
- RH pode atribuir no máximo 1000 bits por colaborador por mês
- Admins não têm limite mas precisam justificar valores acima de 1000
- Não é possível atribuir bits negativos ou zero

### RN002: Hierarquia e Permissões

- Gestores só podem atribuir bits para subordinados diretos
- RH pode atribuir para qualquer colaborador ativo
- Colaboradores inativos não podem receber bits
- Usuários não podem atribuir bits para si mesmos

### RN003: Auditoria e Compliance

- Todas as operações devem ser logadas com timestamp
- Logs de auditoria são imutáveis após criação
- Retenção mínima de 7 anos para logs
- Dados de auditoria incluem: usuário, ação, timestamp, IP, detalhes

### RN004: Integridade dos Dados

- Motivo é obrigatório para todas as atribuições
- Motivo deve ter pelo menos 10 caracteres
- Colaborador deve existir no sistema de RH
- Transações são atômicas (tudo ou nada)

## Critérios de Aceitação

### Gerais

- [ ] Todas as funcionalidades testadas com 80%+ coverage
- [ ] Performance dentro dos requisitos não-funcionais
- [ ] Interface responsiva em dispositivos principais
- [ ] Documentação de APIs atualizada
- [ ] Logs de auditoria funcionando corretamente

### Por Funcionalidade

- [ ] **Autenticação**: SSO + MFA implementado e testado
- [ ] **Atribuição**: Validações, limites e logs funcionando
- [ ] **Relatórios**: Geração, exportação e agendamento ok
- [ ] **Dashboard**: Métricas em tempo real e histórico
- [ ] **Auditoria**: Logs imutáveis e queries eficientes

### Critérios de Entrega

- [ ] Deploy em ambiente de homologação realizado
- [ ] Testes de aceitação executados com usuários finais
- [ ] Documentação de usuário atualizada
- [ ] Treinamento da equipe de suporte concluído
- [ ] Runbooks operacionais documentados
- [ ] Plano de rollback validado

---

## Glossário

**Bits**: Moeda interna da empresa usada para premiação  
**Atribuição**: Ação de dar bits para um colaborador  
**Gestor**: Líder direto de uma equipe  
**RH**: Profissional de Recursos Humanos  
**SSO**: Single Sign-On - autenticação única  
**MFA**: Multi-Factor Authentication  
**RBAC**: Role-Based Access Control

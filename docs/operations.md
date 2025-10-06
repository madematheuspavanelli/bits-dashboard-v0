# Operações - Bits Área Administrativa

Este documento detalha procedimentos operacionais, deployment, monitoramento e troubleshooting para a aplicação frontend da área administrativa de Bits.

## Índice

- [Ambientes](#ambientes)
- [CI/CD Pipeline](#cicd-pipeline)
- [Deploy e Releases](#deploy-e-releases)
- [Monitoramento Frontend](#monitoramento-frontend)
- [Performance e Otimização](#performance-e-otimização)
- [Troubleshooting](#troubleshooting)
- [Runbooks](#runbooks)
- [Alertas e Escalation](#alertas-e-escalation)

## Ambientes

### Desenvolvimento (dev)

- **URL**: https://bits-admin-dev.vercel.app
- **Branch**: `develop`
- **Deploy**: Automático via push (Vercel)
- **APIs**: APIs de desenvolvimento/staging
- **Mock**: MSW habilitado para todas as APIs
- **Logs**: Console + Vercel Analytics
- **Monitoring**: Vercel Vitals

### Homologação (staging)

- **URL**: https://bits-admin-staging.vercel.app
- **Branch**: `release/*` ou `main` (pré-prod)
- **Deploy**: Manual approval required
- **APIs**: APIs de staging (dados reais anonimizados)
- **Mock**: MSW habilitado como fallback
- **Logs**: Console + Sentry (staging)
- **Monitoring**: Lighthouse CI + Sentry

### Produção (prod)

- **URL**: https://bits-admin.company.com
- **Branch**: `main`
- **Deploy**: Manual approval + change window
- **APIs**: APIs de produção
- **Mock**: Desabilitado
- **Logs**: Sentry (produção)
- **Monitoring**: Full observability + alerting

### Configuração de Ambientes

```bash
# Environment-specific configuration
# .env.development
NUXT_PUBLIC_API_BASE_URL=https://api-dev.company.com
NUXT_PUBLIC_ENABLE_MSW=true
NUXT_PUBLIC_ENABLE_DEBUG=true

# .env.staging
NUXT_PUBLIC_API_BASE_URL=https://api-staging.company.com
NUXT_PUBLIC_ENABLE_MSW=false
NUXT_PUBLIC_ENABLE_DEBUG=false

# .env.production
NUXT_PUBLIC_API_BASE_URL=https://api.company.com
NUXT_PUBLIC_ENABLE_MSW=false
NUXT_PUBLIC_ENABLE_DEBUG=false
NUXT_PUBLIC_SENTRY_DSN=https://...
```

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/ci-cd.yml
name: Frontend CI/CD Pipeline

on:
  push:
    branches: [main, develop, "release/*"]
  pull_request:
    branches: [main, develop]

jobs:
  test-and-build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "pnpm"

      - name: Install dependencies
        run: pnpm install

      - name: Type check
        run: pnpm type-check

      - name: Lint
        run: pnpm lint

      - name: Unit tests
        run: pnpm test:unit

      - name: Build
        run: pnpm build

      - name: Bundle analyzer
        run: pnpm analyze

      # E2E tests apenas em staging/prod
      - name: E2E tests
        if: github.ref == 'refs/heads/main' || startsWith(github.ref, 'refs/heads/release/')
        run: |
          pnpm build
          pnpm preview &
          npx wait-on http://localhost:4173
          pnpm test:e2e

      - name: Lighthouse CI
        if: github.ref == 'refs/heads/main'
        run: pnpm lhci autorun

  deploy:
    needs: test-and-build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop' || startsWith(github.ref, 'refs/heads/release/')

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "pnpm"

      - name: Install dependencies
        run: pnpm install

      - name: Build for production
        run: pnpm build

      # Deploy via Vercel
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-args: "--prod"
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
```

    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "pnpm"

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Type checking
        run: pnpm type-check

      - name: Lint
        run: pnpm lint

      - name: Unit tests
        run: pnpm test:unit --coverage

      - name: Integration tests
        run: pnpm test:integration
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/bits_admin_test
          REDIS_URL: redis://localhost:6379

      - name: E2E tests
        run: pnpm test:e2e

      - name: Build
        run: pnpm build

      - name: Upload coverage
        uses: codecov/codecov-action@v3

deploy-dev:
if: github.ref == 'refs/heads/develop'
needs: test
runs-on: ubuntu-latest
environment: development

    steps:
      - name: Deploy to Development
        run: |
          aws ecs update-service \
            --cluster bits-admin-dev \
            --service bits-admin-dev \
            --force-new-deployment

          # Wait for deployment
          aws ecs wait services-stable \
            --cluster bits-admin-dev \
            --services bits-admin-dev

deploy-staging:
if: github.ref == 'refs/heads/main'
needs: test
runs-on: ubuntu-latest
environment: staging

    steps:
      - name: Deploy to Staging
        run: |
          # Deploy with blue-green strategy
          ./scripts/deploy-staging.sh

          # Run smoke tests
          pnpm test:smoke --env=staging

deploy-prod:
if: github.ref == 'refs/heads/main' && github.event_name == 'push'
needs: [test, deploy-staging]
runs-on: ubuntu-latest
environment: production

    steps:
      - name: Production Deployment
        run: |
          # Production deployment with canary
          ./scripts/deploy-production.sh

          # Health checks
          ./scripts/health-check.sh prod

          # Rollback if unhealthy
          if [ $? -ne 0 ]; then
            ./scripts/rollback.sh
            exit 1
          fi

````

### Pipeline Stages

1. **Code Quality**

   - TypeScript compilation
   - ESLint + Prettier
   - Unit tests (80% coverage minimum)
   - Security scanning (Snyk/SAST)

2. **Integration Testing**

   - Database integration tests
   - API contract tests
   - External service mocks
   - Performance benchmarks

3. **End-to-End Testing**

   - Critical user journeys
   - Cross-browser testing
   - Mobile responsiveness
   - Accessibility validation

4. **Build & Package**

   - Production build optimization
   - Docker image creation
   - Artifact signing
   - Vulnerability scanning

5. **Deployment**
   - Blue-green deployment
   - Database migrations
   - Health checks
   - Rollback capability

## Deploy e Releases

### Release Strategy

#### Semantic Versioning

- **Major**: Breaking changes (v2.0.0)
- **Minor**: New features, backward compatible (v1.1.0)
- **Patch**: Bug fixes (v1.0.1)

#### Release Process

```bash
# 1. Create release branch
git checkout develop
git pull origin develop
git checkout -b release/v1.2.0

# 2. Update version and changelog
npm version minor
pnpm changelog

# 3. Create PR to main
git push origin release/v1.2.0
# Create PR: release/v1.2.0 → main

# 4. After approval and tests
git checkout main
git merge release/v1.2.0
git tag v1.2.0
git push origin main --tags

# 5. Merge back to develop
git checkout develop
git merge main
git push origin develop
````

### Deployment Scripts

```bash
#!/bin/bash
# scripts/deploy-production.sh

set -e

# Configuration
CLUSTER="bits-admin-prod"
SERVICE="bits-admin-prod"
IMAGE_TAG="${GITHUB_SHA}"

echo "🚀 Starting production deployment..."

# 1. Update task definition
aws ecs describe-task-definition \
  --task-definition ${SERVICE} \
  --query 'taskDefinition' > task-def.json

# Update image URI
sed -i "s|:latest|:${IMAGE_TAG}|g" task-def.json

# Register new task definition
aws ecs register-task-definition \
  --cli-input-json file://task-def.json

# 2. Canary deployment (10% traffic)
echo "📊 Starting canary deployment..."
aws ecs update-service \
  --cluster ${CLUSTER} \
  --service ${SERVICE} \
  --desired-count 5 \
  --deployment-configuration "maximumPercent=200,minimumHealthyPercent=90"

# 3. Health checks
echo "🏥 Running health checks..."
for i in {1..10}; do
  if curl -f https://bits-admin.company.com/health; then
    echo "✅ Health check passed ($i/10)"
    break
  fi

  if [ $i -eq 10 ]; then
    echo "❌ Health checks failed"
    exit 1
  fi

  sleep 30
done

# 4. Full deployment
echo "🎯 Rolling out to full capacity..."
aws ecs update-service \
  --cluster ${CLUSTER} \
  --service ${SERVICE} \
  --desired-count 10

# 5. Final validation
aws ecs wait services-stable \
  --cluster ${CLUSTER} \
  --services ${SERVICE}

echo "✅ Production deployment completed successfully!"
```

### Rollback Procedures

```bash
#!/bin/bash
# scripts/rollback.sh

CLUSTER="bits-admin-prod"
SERVICE="bits-admin-prod"
PREVIOUS_TASK_DEF=$(aws ecs describe-services \
  --cluster ${CLUSTER} \
  --services ${SERVICE} \
  --query 'services[0].taskDefinition' --output text)

echo "🔄 Rolling back to previous version..."
echo "Previous task definition: ${PREVIOUS_TASK_DEF}"

# Get previous task definition revision
PREV_REVISION=$(($(echo ${PREVIOUS_TASK_DEF} | grep -o '[0-9]*$') - 1))
ROLLBACK_TASK_DEF="${SERVICE}:${PREV_REVISION}"

# Update service with previous task definition
aws ecs update-service \
  --cluster ${CLUSTER} \
  --service ${SERVICE} \
  --task-definition ${ROLLBACK_TASK_DEF}

# Wait for rollback completion
aws ecs wait services-stable \
  --cluster ${CLUSTER} \
  --services ${SERVICE}

echo "✅ Rollback completed successfully!"
```

## Monitoramento e Observabilidade

### Métricas de Sistema

#### Application Metrics

```javascript
const metrics = {
  // Performance
  http_request_duration_seconds: histogram([0.1, 0.5, 1, 2, 5]),
  http_requests_total: counter(["method", "route", "status"]),

  // Business
  bits_assigned_total: counter(["user_role", "department"]),
  bits_amount_histogram: histogram([10, 50, 100, 500, 1000]),
  active_users_gauge: gauge(),

  // Errors
  authentication_failures_total: counter(["type"]),
  database_errors_total: counter(["operation"]),

  // Infrastructure
  redis_cache_hits_total: counter(),
  redis_cache_misses_total: counter(),
  database_connections_active: gauge(),
};
```

#### CloudWatch Custom Metrics

```bash
# Custom metrics via AWS CLI
aws cloudwatch put-metric-data \
  --namespace "BitsAdmin/Application" \
  --metric-data \
    MetricName="BitsAssigned",Value=100,Unit=Count,Dimensions=Name=Environment,Value=prod \
    MetricName="ResponseTime",Value=250,Unit=Milliseconds
```

### Dashboard Configuration

#### Grafana Dashboard (JSON snippet)

```json
{
  "dashboard": {
    "title": "Bits Admin - Production Overview",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{ method }} {{ route }}"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "singlestat",
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~'5..'}[5m]) / rate(http_requests_total[5m]) * 100",
            "format": "percent"
          }
        ]
      }
    ]
  }
}
```

### Log Aggregation

#### Structured Logging

```javascript
const logger = winston.createLogger({
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.CloudWatch({
      logGroupName: "/aws/prod/bits-admin",
      logStreamName: "application",
      awsOptions: { region: "us-east-1" },
    }),
  ],
});

// Usage
logger.info("Bits assigned", {
  userId: "user123",
  assignerId: "manager456",
  amount: 100,
  reason: "Excellent performance",
  correlationId: "req_abc123",
});
```

### Health Checks

#### Application Health Endpoint

```javascript
// /health endpoint
app.get("/health", async (req, res) => {
  const health = {
    status: "healthy",
    timestamp: new Date().toISOString(),
    version: process.env.APP_VERSION,
    checks: {},
  };

  try {
    // Database check
    await db.query("SELECT 1");
    health.checks.database = { status: "healthy", responseTime: "< 100ms" };

    // Redis check
    await redis.ping();
    health.checks.cache = { status: "healthy", responseTime: "< 50ms" };

    // External API check
    const apiResponse = await axios.get("/external-api/health", {
      timeout: 5000,
    });
    health.checks.externalApi = { status: "healthy", responseTime: "< 2s" };
  } catch (error) {
    health.status = "unhealthy";
    health.checks[error.source] = {
      status: "unhealthy",
      error: error.message,
    };
    res.status(503);
  }

  res.json(health);
});
```

## Backup e Recovery

### Database Backup Strategy

#### Automated Backups (RDS)

- **Frequency**: Daily automated backups
- **Retention**: 30 days
- **Window**: 02:00-04:00 UTC (low traffic)
- **Cross-region**: Weekly backup to DR region

#### Manual Backups

```bash
#!/bin/bash
# scripts/backup-database.sh

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="bits_admin_backup_${TIMESTAMP}.sql"
S3_BUCKET="bits-admin-backups"

echo "📦 Creating database backup..."

# Create backup
pg_dump "${DATABASE_URL}" \
  --clean --if-exists --create \
  --verbose --file="${BACKUP_FILE}"

# Compress
gzip "${BACKUP_FILE}"

# Upload to S3
aws s3 cp "${BACKUP_FILE}.gz" "s3://${S3_BUCKET}/manual/"

# Clean local file
rm "${BACKUP_FILE}.gz"

echo "✅ Backup completed: ${BACKUP_FILE}.gz"
```

### Disaster Recovery

#### RTO/RPO Targets

- **RTO**: 4 hours (Recovery Time Objective)
- **RPO**: 1 hour (Recovery Point Objective)
- **DR Site**: AWS us-west-2 (primary: us-east-1)

#### Recovery Procedures

```bash
#!/bin/bash
# scripts/disaster-recovery.sh

echo "🆘 Starting disaster recovery procedure..."

# 1. Promote read replica to primary
aws rds promote-read-replica \
  --db-instance-identifier bits-admin-prod-replica

# 2. Update DNS to point to DR region
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123456789 \
  --change-batch file://dns-failover.json

# 3. Deploy application in DR region
aws ecs update-service \
  --cluster bits-admin-dr \
  --service bits-admin-dr \
  --desired-count 5

# 4. Run smoke tests
pnpm test:smoke --env=dr

echo "✅ Disaster recovery completed"
```

## Troubleshooting

### Common Issues

#### 1. High Response Times

**Symptoms**: API response > 2s, user complaints
**Investigation**:

```bash
# Check database performance
SELECT query, mean_time, calls, total_time
FROM pg_stat_statements
ORDER BY mean_time DESC LIMIT 10;

# Check Redis performance
redis-cli --latency-history

# Check application metrics
curl https://bits-admin.company.com/metrics | grep http_request_duration
```

**Solutions**:

- Scale database read replicas
- Optimize slow queries
- Increase cache TTL
- Scale application instances

#### 2. Authentication Failures

**Symptoms**: Users cannot log in, SAML errors
**Investigation**:

```bash
# Check SAML configuration
curl -v https://sso.company.com/saml/metadata

# Check application logs
aws logs filter-log-events \
  --log-group-name /aws/prod/bits-admin \
  --filter-pattern "SAML ERROR"

# Check user in directory
ldapsearch -x -H ldap://company.com -b "dc=company,dc=com" \
  "(mail=user@company.com)"
```

**Solutions**:

- Verify SAML configuration
- Check certificate expiration
- Validate user permissions in AD
- Restart auth service

#### 3. Database Connection Errors

**Symptoms**: 500 errors, connection timeouts
**Investigation**:

```bash
# Check database status
aws rds describe-db-instances \
  --db-instance-identifier bits-admin-prod

# Check connection pool
SELECT count(*) as active_connections,
       state,
       wait_event_type
FROM pg_stat_activity
WHERE datname = 'bits_admin'
GROUP BY state, wait_event_type;
```

**Solutions**:

- Increase connection pool size
- Scale database instance
- Identify and kill long-running queries
- Implement circuit breaker

### Performance Tuning

#### Database Optimization

```sql
-- Index analysis
SELECT schemaname, tablename, indexname, idx_tups_read, idx_tups_fetch
FROM pg_stat_user_indexes
ORDER BY idx_tups_read DESC;

-- Query optimization
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM audit_logs
WHERE user_id = 'user123'
  AND timestamp >= NOW() - INTERVAL '30 days'
ORDER BY timestamp DESC;

-- Index suggestions
CREATE INDEX CONCURRENTLY idx_audit_logs_user_timestamp
ON audit_logs(user_id, timestamp DESC);
```

#### Application Tuning

```javascript
// Connection pooling
const pool = new Pool({
  host: process.env.DB_HOST,
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASS,
  max: 20, // Maximum connections
  min: 5, // Minimum connections
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000,
});

// Redis optimization
const redis = new Redis({
  host: process.env.REDIS_HOST,
  port: 6379,
  retryDelayOnFailover: 100,
  enableReadyCheck: false,
  maxRetriesPerRequest: 3,
  lazyConnect: true,
});
```

## Runbooks

### Runbook: Application Restart

**Trigger**: High memory usage, memory leaks, unresponsive application

```bash
#!/bin/bash
# Runbook: Application Restart

echo "🔄 Starting application restart procedure..."

# 1. Check current health
curl -f https://bits-admin.company.com/health || echo "Application unhealthy"

# 2. Graceful restart (blue-green)
aws ecs update-service \
  --cluster bits-admin-prod \
  --service bits-admin-prod \
  --force-new-deployment

# 3. Monitor deployment
aws ecs wait services-stable \
  --cluster bits-admin-prod \
  --services bits-admin-prod

# 4. Verify health
for i in {1..5}; do
  if curl -f https://bits-admin.company.com/health; then
    echo "✅ Application healthy after restart"
    exit 0
  fi
  sleep 30
done

echo "❌ Application still unhealthy - escalate to on-call"
exit 1
```

### Runbook: Database Maintenance

**Trigger**: Scheduled maintenance, performance issues

```bash
#!/bin/bash
# Runbook: Database Maintenance

echo "🔧 Starting database maintenance..."

# 1. Enable maintenance mode
curl -X POST https://bits-admin.company.com/admin/maintenance \
  -H "Authorization: Bearer ${ADMIN_TOKEN}"

# 2. Vacuum and analyze
psql "${DATABASE_URL}" -c "
  VACUUM ANALYZE audit_logs;
  VACUUM ANALYZE user_sessions;
  REINDEX TABLE audit_logs;
"

# 3. Update statistics
psql "${DATABASE_URL}" -c "ANALYZE;"

# 4. Disable maintenance mode
curl -X DELETE https://bits-admin.company.com/admin/maintenance \
  -H "Authorization: Bearer ${ADMIN_TOKEN}"

echo "✅ Database maintenance completed"
```

## Alertas e Escalation

### Alert Rules

#### Critical Alerts (P1)

- Application down (health check fails)
- Error rate > 5%
- Response time > 5s (95th percentile)
- Database connection failures
- Authentication system down

#### Warning Alerts (P2)

- Error rate > 1%
- Response time > 2s (95th percentile)
- Disk usage > 80%
- Memory usage > 85%
- Cache hit rate < 70%

#### Info Alerts (P3)

- New deployment started
- Unusual traffic patterns
- Certificate expiring in 30 days

### Escalation Matrix

| Severity      | Response Time     | Escalation                                   |
| ------------- | ----------------- | -------------------------------------------- |
| P1 - Critical | 15 minutes        | On-call engineer → Engineering Manager → CTO |
| P2 - Warning  | 2 hours           | Assigned engineer → Team Lead                |
| P3 - Info     | Next business day | Team backlog                                 |

### Alert Configuration (CloudWatch)

```yaml
# cloudwatch-alarms.yml
ErrorRateAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: BitsAdmin-HighErrorRate
    AlarmDescription: Error rate above 1%
    MetricName: HTTPCode_Target_5XX_Count
    Namespace: AWS/ApplicationELB
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    Threshold: 10
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SNSTopic

ResponseTimeAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: BitsAdmin-HighResponseTime
    MetricName: TargetResponseTime
    Namespace: AWS/ApplicationELB
    Statistic: Average
    Period: 300
    EvaluationPeriods: 3
    Threshold: 2.0
    ComparisonOperator: GreaterThanThreshold
```

### On-Call Procedures

#### Incident Response

1. **Acknowledge**: Confirm receipt of alert within 15 minutes
2. **Assess**: Determine severity and impact
3. **Mitigate**: Implement immediate fixes
4. **Communicate**: Update status page and stakeholders
5. **Resolve**: Fix root cause
6. **Post-mortem**: Document lessons learned

#### Contact Information

- **Primary On-Call**: Slack #bits-admin-alerts
- **Secondary**: Engineering Manager
- **Escalation**: CTO
- **Status Page**: https://status.company.com

---

Este documento é vivo e deve ser atualizado conforme novos procedimentos são implementados ou refinados.

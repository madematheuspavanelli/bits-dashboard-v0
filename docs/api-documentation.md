# APIs Externas - Integração e Contratos

Esta documentação detalha as APIs externas que o frontend consome, incluindo contratos, autenticação e estratégias de mock para desenvolvimento.

## Índice

- [Visão Geral](#visão-geral)
- [API Bits (Principal)](#api-bits-principal)
- [API Sistema RH](#api-sistema-rh)
- [SSO Corporativo](#sso-corporativo)
- [Desenvolvimento com MSW](#desenvolvimento-com-msw)
- [Tratamento de Erros](#tratamento-de-erros)

## Visão Geral

O frontend consome 3 APIs principais:

| API                 | Propósito                              | Autenticação | Status        |
| ------------------- | -------------------------------------- | ------------ | ------------- |
| **Bits API**        | Operações de bits, usuários, histórico | JWT via SSO  | ✅ Disponível |
| **Sistema RH**      | Dados de colaboradores                 | API Key      | ✅ Disponível |
| **SSO Corporativo** | Autenticação de usuários               | SAML 2.0     | ✅ Disponível |

### Ambientes

```bash
# Development
VITE_BITS_API_URL=https://api-dev.bits.company.com/v1
VITE_HR_API_URL=https://api-dev.hr.company.com/v2
VITE_SSO_URL=https://sso-dev.company.com

# Production
VITE_BITS_API_URL=https://api.bits.company.com/v1
VITE_HR_API_URL=https://api.hr.company.com/v2
VITE_SSO_URL=https://sso.company.com
```

## API Bits (Principal)

### Base URL

`https://api.bits.company.com/v1`

### Autenticação

```http
Authorization: Bearer {jwt_token}
Content-Type: application/json
```

### Endpoints Críticos

#### 1. Listar Colaboradores Elegíveis

```http
GET /employees
```

**Query Parameters:**

```typescript
interface EmployeeListParams {
  page?: number; // Página (default: 1)
  limit?: number; // Itens por página (default: 20, max: 100)
  search?: string; // Busca por nome/email
  department?: string; // Filtro por departamento
  managerId?: string; // Filtro por gestor (para gestores)
}
```

**Response:**

```typescript
interface EmployeeListResponse {
  data: Employee[];
  pagination: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
  };
}

interface Employee {
  id: string;
  name: string;
  email: string;
  department: string;
  position: string;
  managerId?: string;
  managerName?: string;
  bitsBalance: number;
  isActive: boolean;
  avatarUrl?: string;
}
```

#### 2. Atribuir Bits

```http
POST /bits/assign
```

**Request:**

```typescript
interface AssignBitsRequest {
  employeeId: string;
  amount: number; // 1-1000
  reason: string; // min 10 chars
  category?: string; // 'performance' | 'recognition' | 'event'
}
```

**Response:**

```typescript
interface AssignBitsResponse {
  id: string;
  employeeId: string;
  amount: number;
  reason: string;
  category: string;
  assignedBy: string;
  assignedAt: string;
  status: "completed" | "pending";
}
```

#### 3. Histórico de Bits

```http
GET /bits/history
```

**Query Parameters:**

```typescript
interface BitsHistoryParams {
  employeeId?: string;
  assignedBy?: string;
  startDate?: string; // ISO 8601
  endDate?: string; // ISO 8601
  page?: number;
  limit?: number;
}
```

**Response:**

```typescript
interface BitsHistoryResponse {
  data: BitsTransaction[];
  pagination: PaginationMeta;
}

interface BitsTransaction {
  id: string;
  employeeId: string;
  employeeName: string;
  amount: number;
  reason: string;
  category: string;
  assignedBy: string;
  assignedByName: string;
  assignedAt: string;
  status: "completed" | "pending" | "cancelled";
}
```

#### 4. Relatórios

```http
GET /reports/bits-summary
```

**Response:**

```typescript
interface BitsSummaryResponse {
  totalAssigned: number;
  totalEmployees: number;
  topEmployees: Array<{
    employeeId: string;
    employeeName: string;
    totalBits: number;
  }>;
  assignmentsByPeriod: Array<{
    period: string;
    amount: number;
  }>;
}
```

### Rate Limiting

- **Limite**: 1000 requests/hora por usuário
- **Headers**: `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- **Retry**: Exponential backoff recomendado

## API Sistema RH

### Base URL

`https://api.hr.company.com/v2`

### Autenticação

```http
X-API-Key: {api_key}
Content-Type: application/json
```

### Endpoints

#### 1. Buscar Colaboradores

```http
GET /employees
```

**Usado para sincronização de dados base**

**Response:**

```typescript
interface HREmployee {
  id: string;
  name: string;
  email: string;
  department: string;
  position: string;
  managerId?: string;
  hireDate: string;
  status: "active" | "inactive";
}
```

## SSO Corporativo

### Protocolo

SAML 2.0

### Endpoints

- **Login**: `https://sso.company.com/login`
- **Logout**: `https://sso.company.com/logout`
- **Metadata**: `https://sso.company.com/metadata`

### Fluxo

1. Redirect para SSO quando não autenticado
2. SSO retorna com SAML response
3. Backend valida e retorna JWT
4. Frontend armazena JWT para requests

## Desenvolvimento com MSW

### Setup MSW (Mock Service Worker)

```typescript
// mocks/handlers.ts
import { rest } from "msw";

export const handlers = [
  // Bits API Mocks
  rest.get("*/api/employees", (req, res, ctx) => {
    return res(
      ctx.json({
        data: mockEmployees,
        pagination: { page: 1, limit: 20, total: 100, totalPages: 5 },
      })
    );
  }),

  rest.post("*/api/bits/assign", (req, res, ctx) => {
    return res(
      ctx.json({
        id: "123",
        employeeId: req.body.employeeId,
        amount: req.body.amount,
        reason: req.body.reason,
        assignedAt: new Date().toISOString(),
        status: "completed",
      })
    );
  }),
];
```

### Dados Mock

```typescript
// mocks/data.ts
export const mockEmployees: Employee[] = [
  {
    id: "1",
    name: "Ana Silva",
    email: "ana.silva@company.com",
    department: "Tecnologia",
    position: "Desenvolvedora Senior",
    managerId: "10",
    managerName: "Carlos Manager",
    bitsBalance: 1250,
    isActive: true,
  },
  // ... mais dados
];
```

### Habilitação por Ambiente

```typescript
// plugins/msw.client.ts
export default defineNuxtPlugin(async () => {
  if (process.env.NODE_ENV === "development") {
    const { worker } = await import("~/mocks/browser");
    worker.start();
  }
});
```

## Tratamento de Erros

### Padrão de Erro da API

```typescript
interface APIError {
  code: string;
  message: string;
  details?: any;
  timestamp: string;
}
```

### Códigos de Erro Comuns

| Código                | Status | Descrição               | Ação Frontend                 |
| --------------------- | ------ | ----------------------- | ----------------------------- |
| `UNAUTHORIZED`        | 401    | Token inválido          | Redirecionar para login       |
| `FORBIDDEN`           | 403    | Sem permissão           | Mostrar erro + disable action |
| `VALIDATION_ERROR`    | 400    | Dados inválidos         | Mostrar erros nos campos      |
| `RATE_LIMIT_EXCEEDED` | 429    | Muitas requests         | Retry com backoff             |
| `EMPLOYEE_NOT_FOUND`  | 404    | Colaborador não existe  | Mostrar erro específico       |
| `INSUFFICIENT_BITS`   | 422    | Limite de bits excedido | Mostrar limite atual          |

### Interceptador HTTP

```typescript
// plugins/api.client.ts
export default defineNuxtPlugin(() => {
  $fetch.create({
    onResponseError({ response }) {
      if (response.status === 401) {
        // Redirect to login
        navigateTo("/login");
      }

      if (response.status === 429) {
        // Show rate limit message
        showToast("Muitas tentativas. Tente novamente em alguns minutos.");
      }
    },
  });
});
```

"samlResponse": "base64_encoded_saml_response"
}

````

**Response:**

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 28800,
    "user": {
      "id": "user123",
      "email": "manager@company.com",
      "role": "gestor",
      "permissions": ["bits:assign:team", "reports:view:team"]
    }
  }
}
````

### Refresh Token

```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## Especificação OpenAPI

```yaml
openapi: 3.0.3
info:
  title: Bits Admin API
  description: API para área administrativa de gestão de Bits
  version: 1.0.0
  contact:
    name: Equipe de Desenvolvimento
    email: dev-team@company.com
  license:
    name: Proprietary

servers:
  - url: https://bits-admin.company.com/api/v1
    description: Production server
  - url: https://bits-admin-staging.company.com/api/v1
    description: Staging server

security:
  - BearerAuth: []

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    User:
      type: object
      properties:
        id:
          type: string
          example: "user123"
        email:
          type: string
          format: email
          example: "john.doe@company.com"
        name:
          type: string
          example: "John Doe"
        role:
          type: string
          enum: [gestor, rh, admin]
        department:
          type: string
          example: "Engineering"
        isActive:
          type: boolean
          default: true

    BitsTransaction:
      type: object
      properties:
        id:
          type: string
          example: "tx123"
        userId:
          type: string
          example: "user123"
        assignerId:
          type: string
          example: "manager456"
        amount:
          type: integer
          minimum: 1
          example: 100
        reason:
          type: string
          minLength: 10
          example: "Excellent performance in Q3"
        timestamp:
          type: string
          format: date-time
          example: "2025-09-24T10:30:00Z"
        type:
          type: string
          enum: [assignment, bonus, adjustment]
          example: "assignment"

    ApiResponse:
      type: object
      properties:
        success:
          type: boolean
        data:
          type: object
        error:
          type: object
          properties:
            code:
              type: string
            message:
              type: string
            details:
              type: object

    ValidationError:
      type: object
      properties:
        success:
          type: boolean
          example: false
        error:
          type: object
          properties:
            code:
              type: string
              example: "VALIDATION_ERROR"
            message:
              type: string
              example: "Validation failed"
            details:
              type: array
              items:
                type: object
                properties:
                  field:
                    type: string
                  message:
                    type: string

paths:
  /health:
    get:
      summary: Health check endpoint
      tags: [System]
      security: []
      responses:
        "200":
          description: System is healthy
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    example: "healthy"
                  timestamp:
                    type: string
                    format: date-time
                  version:
                    type: string
                    example: "1.0.0"
                  checks:
                    type: object

  /users:
    get:
      summary: List users
      tags: [Users]
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
        - name: search
          in: query
          schema:
            type: string
        - name: department
          in: query
          schema:
            type: string
        - name: role
          in: query
          schema:
            type: string
            enum: [gestor, rh, admin]
      responses:
        "200":
          description: List of users
          content:
            application/json:
              schema:
                allOf:
                  - $ref: "#/components/schemas/ApiResponse"
                  - type: object
                    properties:
                      data:
                        type: object
                        properties:
                          users:
                            type: array
                            items:
                              $ref: "#/components/schemas/User"
                          pagination:
                            type: object
                            properties:
                              page:
                                type: integer
                              limit:
                                type: integer
                              total:
                                type: integer
                              totalPages:
                                type: integer

  /users/{userId}/bits:
    post:
      summary: Assign bits to user
      tags: [Bits]
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [amount, reason]
              properties:
                amount:
                  type: integer
                  minimum: 1
                  maximum: 10000
                  example: 100
                reason:
                  type: string
                  minLength: 10
                  maxLength: 500
                  example: "Excellent performance in Q3 project"
      responses:
        "201":
          description: Bits assigned successfully
          content:
            application/json:
              schema:
                allOf:
                  - $ref: "#/components/schemas/ApiResponse"
                  - type: object
                    properties:
                      data:
                        $ref: "#/components/schemas/BitsTransaction"
        "400":
          description: Invalid request
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ValidationError"
        "403":
          description: Insufficient permissions
        "404":
          description: User not found

  /bits/history:
    get:
      summary: Get bits transaction history
      tags: [Bits]
      parameters:
        - name: userId
          in: query
          schema:
            type: string
        - name: assignerId
          in: query
          schema:
            type: string
        - name: startDate
          in: query
          schema:
            type: string
            format: date
        - name: endDate
          in: query
          schema:
            type: string
            format: date
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        "200":
          description: Transaction history
          content:
            application/json:
              schema:
                allOf:
                  - $ref: "#/components/schemas/ApiResponse"
                  - type: object
                    properties:
                      data:
                        type: object
                        properties:
                          transactions:
                            type: array
                            items:
                              $ref: "#/components/schemas/BitsTransaction"
                          pagination:
                            type: object

  /reports/bits:
    get:
      summary: Generate bits report
      tags: [Reports]
      parameters:
        - name: period
          in: query
          required: true
          schema:
            type: string
            enum: [weekly, monthly, quarterly]
        - name: department
          in: query
          schema:
            type: string
        - name: format
          in: query
          schema:
            type: string
            enum: [json, csv, pdf]
            default: json
      responses:
        "200":
          description: Report data
          content:
            application/json:
              schema:
                allOf:
                  - $ref: "#/components/schemas/ApiResponse"
                  - type: object
                    properties:
                      data:
                        type: object
                        properties:
                          reportId:
                            type: string
                          period:
                            type: string
                          totalBitsAssigned:
                            type: integer
                          uniqueRecipients:
                            type: integer
                          topRecipients:
                            type: array
                          departmentBreakdown:
                            type: object
                          downloadUrl:
                            type: string
                            description: URL for CSV/PDF download
```

## Endpoints

### System Endpoints

#### GET /health

**Descrição**: Health check do sistema  
**Autenticação**: Não requerida  
**Response**: Status do sistema e dependências

```bash
curl https://bits-admin.company.com/api/v1/health
```

#### GET /version

**Descrição**: Versão da API e build info  
**Autenticação**: Não requerida

```bash
curl https://bits-admin.company.com/api/v1/version
```

### Authentication Endpoints

#### POST /auth/login

**Descrição**: Autenticação via SAML  
**Body**: SAML response  
**Response**: JWT tokens e user info

#### POST /auth/refresh

**Descrição**: Renovar access token  
**Body**: Refresh token  
**Response**: Novo access token

#### POST /auth/logout

**Descrição**: Invalidar tokens  
**Headers**: Authorization Bearer token

### User Management

#### GET /users

**Descrição**: Listar usuários com paginação e filtros  
**Permissions**: Qualquer role autenticada  
**Query Params**: page, limit, search, department, role

```bash
curl -H "Authorization: Bearer TOKEN" \
  "https://bits-admin.company.com/api/v1/users?page=1&limit=20&department=Engineering"
```

#### GET /users/{id}

**Descrição**: Obter detalhes de um usuário específico  
**Permissions**: Gestor (apenas equipe), RH/Admin (todos)

```bash
curl -H "Authorization: Bearer TOKEN" \
  https://bits-admin.company.com/api/v1/users/user123
```

### Bits Management

#### POST /users/{userId}/bits

**Descrição**: Atribuir bits a um usuário  
**Permissions**: Gestor (apenas equipe), RH/Admin (todos)  
**Body**: amount, reason

```bash
curl -X POST \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"amount": 100, "reason": "Excellent performance in Q3"}' \
  https://bits-admin.company.com/api/v1/users/user123/bits
```

#### POST /bits/bulk-assign

**Descrição**: Atribuir bits em lote  
**Permissions**: RH/Admin apenas  
**Body**: Array de atribuições

```bash
curl -X POST \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "assignments": [
      {"userId": "user123", "amount": 100, "reason": "Q3 Performance"},
      {"userId": "user456", "amount": 150, "reason": "Project Leadership"}
    ]
  }' \
  https://bits-admin.company.com/api/v1/bits/bulk-assign
```

#### GET /bits/history

**Descrição**: Histórico de transações de bits  
**Query Params**: userId, assignerId, startDate, endDate, page, limit

```bash
curl -H "Authorization: Bearer TOKEN" \
  "https://bits-admin.company.com/api/v1/bits/history?userId=user123&startDate=2025-09-01"
```

### Reports

#### GET /reports/bits

**Descrição**: Relatórios de bits  
**Query Params**: period, department, format

```bash
curl -H "Authorization: Bearer TOKEN" \
  "https://bits-admin.company.com/api/v1/reports/bits?period=monthly&format=json"
```

#### GET /reports/dashboard

**Descrição**: Métricas para dashboard  
**Response**: KPIs e métricas em tempo real

### Audit

#### GET /audit/logs

**Descrição**: Logs de auditoria  
**Permissions**: Admin apenas  
**Query Params**: userId, action, startDate, endDate

```bash
curl -H "Authorization: Bearer TOKEN" \
  "https://bits-admin.company.com/api/v1/audit/logs?action=bits.assign&startDate=2025-09-01"
```

## Exemplos de Integração

### JavaScript/Node.js Client

```javascript
class BitsAdminClient {
  constructor(baseUrl, token) {
    this.baseUrl = baseUrl;
    this.token = token;
  }

  async request(method, endpoint, data = null) {
    const url = `${this.baseUrl}${endpoint}`;
    const options = {
      method,
      headers: {
        Authorization: `Bearer ${this.token}`,
        "Content-Type": "application/json",
      },
    };

    if (data) {
      options.body = JSON.stringify(data);
    }

    const response = await fetch(url, options);

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }

    return response.json();
  }

  // User methods
  async getUsers(filters = {}) {
    const query = new URLSearchParams(filters).toString();
    return this.request("GET", `/users?${query}`);
  }

  async getUser(userId) {
    return this.request("GET", `/users/${userId}`);
  }

  // Bits methods
  async assignBits(userId, amount, reason) {
    return this.request("POST", `/users/${userId}/bits`, {
      amount,
      reason,
    });
  }

  async getBitsHistory(filters = {}) {
    const query = new URLSearchParams(filters).toString();
    return this.request("GET", `/bits/history?${query}`);
  }

  // Reports
  async generateReport(period, options = {}) {
    const query = new URLSearchParams({ period, ...options }).toString();
    return this.request("GET", `/reports/bits?${query}`);
  }
}

// Usage
const client = new BitsAdminClient(
  "https://bits-admin.company.com/api/v1",
  "your-jwt-token"
);

try {
  // Assign bits
  const result = await client.assignBits(
    "user123",
    100,
    "Great work on the project"
  );
  console.log("Bits assigned:", result.data);

  // Get report
  const report = await client.generateReport("monthly", {
    department: "Engineering",
    format: "json",
  });
  console.log("Report:", report.data);
} catch (error) {
  console.error("API Error:", error);
}
```

### Python Client

```python
import requests
from typing import Optional, Dict, Any
import json

class BitsAdminClient:
    def __init__(self, base_url: str, token: str):
        self.base_url = base_url.rstrip('/')
        self.session = requests.Session()
        self.session.headers.update({
            'Authorization': f'Bearer {token}',
            'Content-Type': 'application/json'
        })

    def request(self, method: str, endpoint: str, data: Optional[Dict] = None) -> Dict[str, Any]:
        url = f"{self.base_url}{endpoint}"

        response = self.session.request(
            method=method,
            url=url,
            json=data
        )

        response.raise_for_status()
        return response.json()

    def get_users(self, **filters) -> Dict[str, Any]:
        """Get users with optional filters"""
        params = '&'.join(f"{k}={v}" for k, v in filters.items())
        endpoint = f"/users?{params}" if params else "/users"
        return self.request('GET', endpoint)

    def assign_bits(self, user_id: str, amount: int, reason: str) -> Dict[str, Any]:
        """Assign bits to a user"""
        return self.request('POST', f"/users/{user_id}/bits", {
            'amount': amount,
            'reason': reason
        })

    def get_bits_history(self, **filters) -> Dict[str, Any]:
        """Get bits transaction history"""
        params = '&'.join(f"{k}={v}" for k, v in filters.items())
        endpoint = f"/bits/history?{params}" if params else "/bits/history"
        return self.request('GET', endpoint)

    def generate_report(self, period: str, **options) -> Dict[str, Any]:
        """Generate bits report"""
        params = {'period': period, **options}
        query = '&'.join(f"{k}={v}" for k, v in params.items())
        return self.request('GET', f"/reports/bits?{query}")

# Usage example
if __name__ == "__main__":
    client = BitsAdminClient(
        'https://bits-admin.company.com/api/v1',
        'your-jwt-token'
    )

    try:
        # Assign bits
        result = client.assign_bits('user123', 100, 'Excellent performance')
        print(f"Bits assigned: {result['data']}")

        # Get monthly report
        report = client.generate_report('monthly', department='Engineering')
        print(f"Total bits assigned: {report['data']['totalBitsAssigned']}")

    except requests.HTTPError as e:
        print(f"HTTP Error: {e}")
    except Exception as e:
        print(f"Error: {e}")
```

## Rate Limiting

### Limites por Role

- **Gestor**: 500 requests/hour
- **RH**: 1000 requests/hour
- **Admin**: 2000 requests/hour

### Headers de Rate Limit

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1695556800
```

### Response para Limite Excedido

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Limit: 1000/hour",
    "retryAfter": 3600
  }
}
```

## Versionamento

### Estratégia

- **URL Path**: `/api/v1`, `/api/v2`
- **Backward Compatibility**: Mantida por no mínimo 12 meses
- **Deprecation**: Headers de warning 6 meses antes da remoção

### Headers de Versão

```http
API-Version: 1.0.0
API-Deprecated: false
API-Sunset: 2026-01-01T00:00:00Z
```

### Migration Guide

Quando uma nova versão for lançada, um guia de migração detalhado será fornecido com:

- Breaking changes
- Novos endpoints
- Deprecated features
- Migration timeline

---

Para mais informações ou suporte com a API, entre em contato com a equipe de desenvolvimento.

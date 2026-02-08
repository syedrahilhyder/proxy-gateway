# API Gateway

Proxy Service with Authentication on Every Request

## Port
8080

## Features

- Routes requests to appropriate microservices
- Validates JWT tokens on every request (except login)
- Adds X-User-Id header for downstream services
- Returns 401 Unauthorized for invalid/missing tokens

## Routes

### /api/auth/** → Auth Service (8081)
- Login endpoint bypasses authentication
- Validation endpoint requires authentication

### /api/accounts/** → Account Service (8082)
- All endpoints require authentication
- JWT validated before forwarding

## How It Works

1. Client sends request with Authorization header
2. AuthenticationFilter extracts JWT token
3. Calls Auth Service to validate token
4. If valid, adds X-User-Id header
5. Forwards request to target service
6. Returns response to client

## Configuration

Routes configured in `src/main/resources/application.yml`

## Running

```bash
mvn spring-boot:run
```

## Testing

All requests should go through the gateway on port 8080:

```bash
# Login (no auth required)
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "password123"}'

# Get accounts (auth required)
curl -X GET http://localhost:8080/api/accounts \
  -H "Authorization: Bearer <your-token>"
```

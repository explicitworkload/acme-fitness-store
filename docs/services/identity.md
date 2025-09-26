## Identity Service API

Base URL: default Spring port (e.g., `http://localhost:8080`)

### GET /whoami

Returns basic information about the authenticated principal. If unauthenticated, returns `{}`.

Response 200 body:

```json
{ "userId": "string", "userName": "string" }
```

Example:

```bash
curl -s http://localhost:8080/whoami | jq
```


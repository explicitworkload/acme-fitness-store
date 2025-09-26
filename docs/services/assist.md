## Assist Service API

Base URL: default Spring port (e.g., `http://localhost:8080`)

All endpoints under prefix `/ai`.

### POST /ai/question

Request body:

```json
{
  "page": "optional string",
  "productId": "optional string",
  "messages": [
    { "role": "user|assistant|system", "content": "string" }
  ]
}
```

Response 200 body:

```json
{ "messages": ["answer string"] }
```

Example:

```bash
curl -s -X POST http://localhost:8080/ai/question \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Hello"}]}' | jq
```

### POST /ai/hello

Request body:

```json
{
  "page": "string",
  "userId": "string",
  "conversationId": "string"
}
```

Response 200 body:

```json
{
  "conversationId": "string",
  "greeting": "string",
  "suggestedPrompts": ["string"]
}
```

Response 400: returns plain error message for invalid input.


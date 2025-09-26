## Payment Service API

Base URL: default Spring port (e.g., `http://localhost:8080`)

### POST /pay

Request body:

```json
{
  "card": {
    "number": "string",
    "expYear": "YYYY",
    "expMonth": "MM",
    "ccv": "string"
  },
  "total": "amount as string"
}
```

Successful response 200:

```json
{
  "success": true,
  "message": "transaction successful",
  "amount": "100",
  "transactionID": "uuid",
  "status": 200
}
```

Failure responses use status 400 with descriptive message and transactionID of "-1", "-2", or "-3" depending on the validation failure.

Example:

```bash
curl -s -X POST http://localhost:8080/pay \
  -H 'Content-Type: application/json' \
  -d '{"card":{"number":"42424242","expYear":"2099","expMonth":"12","ccv":"123"},"total":"100"}' | jq
```


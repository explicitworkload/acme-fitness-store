## Catalog Service API

Base URL: default Spring port (e.g., `http://localhost:8080`)

### GET /products

Returns all products.

Response 200 body:

```json
{
  "data": [
    {
      "id": "string",
      "imageUrl1": "string",
      "imageUrl2": "string",
      "imageUrl3": "string",
      "name": "string",
      "shortDescription": "string",
      "description": "string",
      "price": 0,
      "tags": ["tag1", "tag2"]
    }
  ]
}
```

Example:

```bash
curl -s http://localhost:8080/products | jq
```

### GET /products/{id}

Returns a single product by ID.

Response 200 body:

```json
{
  "data": {
    "id": "string",
    "imageUrl1": "string",
    "imageUrl2": "string",
    "imageUrl3": "string",
    "name": "string",
    "shortDescription": "string",
    "description": "string",
    "price": 0,
    "tags": ["tag1", "tag2"]
  },
  "status": 200
}
```

Response 404 body: standard Spring error JSON.


## Cart Service API

Base URL: `http://localhost:5000`

Authorization: Bearer token required (see `AUTH_MODE` and `AUTH_URL` in `apps/acme-cart/cart.py`). Provide header `Authorization: Bearer <token>`.

### GET /cart/items/{userid}
Returns items in user's cart.

Response 200 body:

```json
{ "userid": "string", "cart": [ {"itemid":"string","name":"string","description":"string","quantity":1,"price":10.5} ] }
```

Response 204 when no items.

### GET or POST /cart/items/total/{userid}
Returns total quantity of items.

```json
{ "userid": "string", "cartitemtotal": 3 }
```

### GET /cart/all
Returns all carts.

```json
{ "all carts": [ { "id": "user", "cart": [ ... ] } ] }
```

### GET or POST /cart/item/add/{userid}
Adds an item or increases quantity if existing.

Request body example:

```json
{ "itemid": "250", "name": "redpants", "description": "red is awesome", "price": 100, "quantity": 2 }
```

Response:

```json
{ "userid": "string" }
```

### GET or POST /cart/modify/{userid}
Replaces the entire cart.

Request body:

```json
{ "cart": [ {"description":"...","itemid":"...","name":"...","price":100,"quantity":22} ] }
```

### GET or POST /cart/item/modify/{userid}
Modifies or removes a specific item. If `quantity` is 0, item is removed.

Request body:

```json
{ "itemid": "250", "quantity": 0 }
```

### GET or POST /cart/clear/{userid}
Clears the user's cart. Returns 200 empty body.

### GET /cart/total/{userid}
Computes total price across items.

```json
{ "userid": "string", "carttotal": 123.45 }
```

### Misc

- GET `/` renders hello page.
- GET `/env` returns Redis info.

### Examples

```bash
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:5000/cart/items/$USER | jq
```


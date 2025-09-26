## Order Service API

Base URL: as configured (commonly `http://localhost:5000` for ASP.NET Core).

Authorization: Uses `AuthorizeResource` filter; include `Authorization: Bearer <token>` when required by deployment.

### POST /order/add/{userid}

Creates an order and attempts payment by calling the Payment service.

Request body (Order):

```json
{
  "date": "optional",
  "paid": "ignored on create",
  "userId": "ignored, path param used",
  "firstname": "string",
  "lastname": "string",
  "email": "string",
  "delivery": "string",
  "total": "string",
  "address": {"street":"","city":"","zip":"","state":"","country":""},
  "card": {"type":"","number":"","expMonth":"","expYear":"","ccv":""},
  "cart": [ {"id":"","description":"","quantity":1,"price":"10"} ]
}
```

Response 200 body:

```json
{
  "userid": "string",
  "order_id": "guid",
  "payment": {
    "amount": "string",
    "message": "string",
    "success": "string",
    "status": 200,
    "transactionID": "string"
  }
}
```

Notes:
- The service forwards a POST to Payment at `/pay` with `{ card, total }`.
- If Payment returns a non-OK/Unauthorized/BadRequest/PaymentRequired status, an empty payment object is returned and order remains pending.

Example:

```bash
curl -s -X POST "http://localhost:5000/order/add/alice" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "firstname":"Alice","lastname":"Doe","email":"alice@example.com","delivery":"standard","total":"100",
    "address":{"street":"1 Main","city":"NYC","zip":"10001","state":"NY","country":"US"},
    "card":{"type":"visa","number":"42424242","expMonth":"12","expYear":"2099","ccv":"123"},
    "cart":[{"id":"sku-1","description":"item","quantity":1,"price":"100"}]
  }' | jq
```

### GET /order/all

Returns all orders.

Response 200 body:

```json
[
  { "userid":"string", "firstname":"","lastname":"","address":{}, "email":"", "delivery":"", "card":{}, "cart":[], "total":"" }
]
```

### GET /order/{userId}

Returns all orders for a user. 404 when not found.


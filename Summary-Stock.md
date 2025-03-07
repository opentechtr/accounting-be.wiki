## StockController API Endpoints Summary

| **HTTP Method** | **Endpoint** | **Description** | **Success Response** | **Error Responses** |
|---------------|-------------|-------------|---------------|---------------|
| **POST** | `/api/stocks` | Create a stock entry | 201 Created | 400, 404 |
| **GET** | `/api/stocks/{id}` | Get stock by ID | 200 OK | 404 |
| **GET** | `/api/stocks` | Get all stock entries | 200 OK | 204 |
| **PUT** | `/api/stocks/{id}` | Update a stock entry | 200 OK | 400, 404 |
| **DELETE** | `/api/stocks/{id}` | Delete a stock entry | 204 No Content | 404 |

### Notes:
- **Success Response**: The expected HTTP status code when the request is successful.
- **Error Responses**: Possible error status codes that the endpoint may return.
- **Stock Constraints**:
  - `quantity` must be **zero or positive**.
  - `product` and `warehouse` must exist before creating or updating a stock entry.

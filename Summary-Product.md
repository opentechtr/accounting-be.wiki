
## ProductController API Endpoints Summary

| **HTTP Method** | **Endpoint** | **Description** | **Success Response** | **Error Responses** |
|---------------|-------------|-------------|---------------|---------------|
| **POST** | `/api/products` | Create a product | 201 Created | 400, 409 |
| **GET** | `/api/products/{id}` | Get product by ID | 200 OK | 404 |
| **GET** | `/api/products` | Get all products | 200 OK | 204 |
| **GET** | `/api/products/category/{categoryId}` | Get products by category | 200 OK | 404 |
| **PUT** | `/api/products/{id}` | Update a product | 200 OK | 400, 404, 409 |
| **DELETE** | `/api/products/{id}` | Delete a product | 204 No Content | 404 |
| **GET** | `/api/products/search?name={name}` | Search products by name | 200 OK | 404 |

### Notes:
- **Success Response**: The expected HTTP status code when the request is successful.
- **Error Responses**: Possible error status codes that the endpoint may return.



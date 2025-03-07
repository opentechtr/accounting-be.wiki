## CategoryController API Endpoints Summary

| **HTTP Method** | **Endpoint** | **Description** | **Success Response** | **Error Responses** |
|---------------|-------------|-------------|---------------|---------------|
| **POST** | `/api/categories` | Create a category | 201 Created | 400, 409 |
| **GET** | `/api/categories/{id}` | Get category by ID | 200 OK | 404 |
| **GET** | `/api/categories` | Get all categories | 200 OK | 204 |
| **PUT** | `/api/categories/{id}` | Update a category | 200 OK | 400, 404, 409 |
| **DELETE** | `/api/categories/{id}` | Delete a category | 204 No Content | 400, 404 |
| **GET** | `/api/categories/search?name={name}` | Search categories by name | 200 OK | 404 |

### Notes:
- **Success Response**: The expected HTTP status code when the request is successful.
- **Error Responses**: Possible error status codes that the endpoint may return.

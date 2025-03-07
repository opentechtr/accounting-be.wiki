## WarehouseController API Endpoints Summary

| **HTTP Method** | **Endpoint** | **Description** | **Success Response** | **Error Responses** |
|---------------|-------------|-------------|---------------|---------------|
| **POST** | `/api/warehouses` | Create a warehouse | 201 Created | 400, 409 |
| **GET** | `/api/warehouses/{id}` | Get warehouse by ID | 200 OK | 404 |
| **GET** | `/api/warehouses` | Get all warehouses | 200 OK | 204 |
| **PUT** | `/api/warehouses/{id}` | Update a warehouse | 200 OK | 400, 404, 409 |
| **DELETE** | `/api/warehouses/{id}` | Delete a warehouse | 204 No Content | 400, 404 |

### Notes:
- **Success Response**: The expected HTTP status code when the request is successful.
- **Error Responses**: Possible error status codes that the endpoint may return.
- **Warehouse Constraints**:
  - `name` must be unique and cannot be empty.
  - `location` is mandatory.
  - A warehouse **cannot be deleted** if it has associated stock entries.

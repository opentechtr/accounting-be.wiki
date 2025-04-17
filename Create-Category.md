# Category Management API Documentation

## Overview 
This API is designed to create a new category. It enforces a uniqueness constraint on the category name to prevent duplicates and a maximum length constraint on the description. Any validation errors are handled by throwing the appropriate exceptions. `/categories` endpoint accepts `POST` requests for category creation. Both request and response bodies use dedicated DTO classes to ensure consistency and separation of concerns.

## Create Category DTO

The `CreateCategoryDTO` encapsulates the fields required for creating a new category, ensuring that the category's unique name and optional description are provided.

| Field       | Type   | Validation                   | Description                           |
|-------------|--------|------------------------------|---------------------------------------|
| name        | String | Required, must not be blank  | The unique name of the category       |
| description | String | Optional, max 255 characters | Brief details about the category      |

### Sample CreateCategoryDTO
```json
{
  "name": "Sample Category",
  "description": "This is a sample category."
}
```

## Category Response DTO 
This DTO represents the data returned after a successful category creation. It includes an additional auto-generated id field that uniquely identifies the created category.


### Sample CategoryResponseDTO
```json
{
 "id": 1,
 "name": "Sample Category",
 "description": "This is a sample category." 
}
```
---

## API Endpoints

### `POST /categories`
This endpoint accepts a request to create a new category. 

##### Sample Request Body: 
```json
{
  "name": "Sample Category",
  "description": "This is a sample category."
}
```
#### Response:
If the category is successfully created, the API will return a `CategoryResponseDTO`.

##### Sample Success Response:
```json
{
    "status": "SUCCESS",
    "httpStatus": 200,
    "data": {
        "id": 1,
        "name": "Sample Category",
        "description": "This is a sample category."
    }
}
```

#### Status Codes:
- **201 Created**: If the category is successfully created.
- **400 Bad Request**: If any validation fails (e.g., if required fields are missing or incorrect).
- **409 Conflict**: If the category name already exists (EntityConflictException).
---

## Service Layer - `CategoryService`
The layer is responsible for enforcing business rules, transforming the request DTO into a persistent entity, managing the transaction lifecycle, and returning a structured response DTO after successful persistence.

### `saveCategory(CreateCategoryDTO categoryDTO)`
The method contains the following steps to save a new category:
1. Converts the incoming `CreateCategoryDTO` into a `Category` entity.
2. Sets the entity's status to ACTIVE as a default initialization.
3. Validates if a category with the same name already exists in the database.
4. Throws an `EntityConflictException` if a duplicate category is found.
5. Persists the new category to the database using the repository.
6. Converts the saved entity into a `CategoryResponseDTO`.
7. Returns the response DTO containing the persisted category details.

---

## Exception Handling

- **EntityConflictException**: This exception is thrown when an attempt to create a category with an existing name is made.

---

## Conclusion
The Category Management API provides a mechanism to create and manage categories within the system. By enforcing a uniqueness constraint on category names and validating description lengths, it ensures data integrity and consistency. The service layer cleanly separates concerns—handling business rules, conflict detection, transaction management, and mapping between DTOs and persistent entities. Standard HTTP status codes and clear error responses (e.g., 409 Conflict for duplicate names) let clients handle API results consistently.

---

## References

- [Create Product Documentation](https://github.com/opentechtr/accounting-be/wiki/Create-Product)  

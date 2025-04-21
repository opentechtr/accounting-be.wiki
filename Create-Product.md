
# Product Management API Documentation

## Overview
This API is designed to manage the creation of new products. It verifies if a product with the same code already exists and checks the validity of the category provided. If any validation fails, appropriate exceptions are thrown. The product creation process is carried out via a `POST` request that accepts the necessary details in the request body and returns the created product data as a response.

## Product Response DTO

The `ProductResponseDTO` is the Data Transfer Object (DTO) used to transfer the product data in API requests and responses.

### Fields
- **name** (`String`): The name of the product.  
  - **Validation**: Must not be blank.

- **code** (`String`): The unique code that identifies the product.  
  - **Validation**: Must not be blank.

- **description** (`String`): A detailed description of the product.  
  - **Optional** field.

- **price** (`BigDecimal`): The price of the product.  
  - **Validation**: Must not be null and must be a positive value.

- **categoryId** (`Long`): The ID of the category that the product belongs to.  
  - **Validation**: Must not be null.

### Example ProductResponseDTO JSON:
```json
{
  "name": "Sample Product",
  "code": "SP12345",
  "description": "This is a sample product.",
  "price": 100.0,
  "categoryId": 1
}
```

---

## API Endpoints

### `POST /products`
This endpoint is used to create a new product. The request must include the product details in the request body.

#### Request Body:
```json
{
  "name": "Sample Product",
  "code": "SP12345",
  "description": "This is a sample product.",
  "price": 100.0,
  "categoryId": 1
}
```

#### Response:
If the product is successfully created, the API will return a `ProductResponseDTO` with the created product's details.

##### Example Response:
```json
{
  "success": true,
  "data": {
    "name": "Sample Product",
    "code": "SP12345",
    "description": "This is a sample product.",
    "price": 100.0,
    "categoryId": 1
  }
}
```

#### Status Codes:
- **201 Created**: If the product is successfully created.
- **400 Bad Request**: If any validation fails (e.g., if required fields are missing or incorrect).
- **409 Conflict**: If the product code already exists (DuplicateException).

### `GET /products/category/{categoryId}`
This endpoint retrieves all products under a specific category.

#### Path Parameter:
- `categoryId` (`Long`): The ID of the category to fetch products for.

#### Response:
Returns a list of `ProductResponseDTO` objects matching the specified category.

##### Example Response:
```json
{
  "success": true,
  "data": [
    {
      "name": "Product A",
      "code": "PA123",
      "description": "First product in category",
      "price": 99.99,
      "categoryId": 1
    },
    {
      "name": "Product B",
      "code": "PB456",
      "description": "Second product in category",
      "price": 149.50,
      "categoryId": 1
    }
  ]
}
```

#### Status Codes:
- **200 OK**: Returns the list of products in JSON format.
- **404 Not Found**: Returns a JSON response with "Products not found for categoryId: {categoryId}"

### `PUT /products`

This endpoint updates an existing product. The request body must include the updated product details.

#### Request Body:
```json
{
  "id": 1,
  "name": "Updated Product",
  "code": "UP12345",
  "description": "Updated product description.",
  "price": 150.0,
  "categoryId": 2
}
}

##### Example Response:
{
  "success": true,
  "data": {
    "name": "Updated Product",
    "code": "UP12345",
    "description": "Updated product description.",
    "price": 150.0,
    "categoryId": 2
  }
}

#### Status Codes:
- **200 OK**: Returns the updated product in JSON format.
- **400 Bad Request**: If required fields are missing or invalid.
- **404 Not Found**: If no product is found with the given id.
- **409 Conflict**: If the new code already exists in another product.


### `DELETE /products/{id}`
This endpoint deletes a product by its ID.

#### Path Parameter:
- `id` (`Long`): The ID of the product to be deleted.

#### Response:
Returns a success message if the product is successfully deleted.

##### Example Response:
```json
{
  "success": true,
  "message": "Product successfully deleted"
}

#### Status Codes:
- **204 No Content**: Product successfully deleted.
- **404 Not Found**: Returns a JSON response with "Product not found"

---

## Service Layer - `ProductService`

The service layer is responsible for handling the product creation logic, including validation and conversion of data.

### `saveProduct(ProductResponseDTO productResponseDTO)`:
This method handles the product creation. It performs the following steps:
1. Verifies if a product with the same code already exists in the system. If so, it throws a `DuplicateException`.
2. Retrieves the `Category` entity based on the `categoryId`. If no category is found, it throws an `EntityNotFoundException`.
3. Converts the `ProductResponseDTO` into a `Product` entity using a DTO converter.
4. Sets the `category` for the product and saves it into the repository.
5. Converts the saved `Product` entity back into a `ProductResponseDTO` and returns it.

#### Example of Exception Handling:
- **DuplicateException**: Thrown when a product with the same code already exists.
- **EntityNotFoundException**: Thrown when the category with the provided `categoryId` does not exist.



---

## Error Handling

- **DuplicateException**: This exception is thrown when an attempt to create a product with an existing code is made.
  
- **EntityNotFoundException**: This exception is thrown when a requested category is not found in the database.

---

## Conclusion
This API documentation provides an overview of the product creation process, validation mechanisms, and error handling for product-related operations. By using DTOs, the data is transferred efficiently and safely between the front-end and back-end. Proper validation and exception handling ensure that only valid data enters the system, and clients receive clear error messages when something goes wrong.

---

## References
- [DTO (Data Transfer Object)](https://en.wikipedia.org/wiki/Data_transfer_object)
- [Spring Boot Service Layer](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#using-spring-boot)
- [Exception Handling in Spring](https://www.baeldung.com/exception-handling-for-rest-with-spring)

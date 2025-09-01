# Express Products & Cart API

This is a simple Node.js/Express service with two endpoints:

- **GET /products**: Returns a hardcoded list of products (id, name, price).
- **POST /cart**: Accepts a product ID and quantity, returns the total price.

## Usage

1. Install dependencies:
   ```powershell
   npm install
   ```
2. Start the server:
   ```powershell
   npm start
   ```
3. Test endpoints:
   - GET http://localhost:3000/products
   - POST http://localhost:3000/cart
     ```json
     {
       "productId": 1,
       "quantity": 2
     }
     ```

## Example Products

```
[
  { "id": 1, "name": "Laptop", "price": 1200 },
  { "id": 2, "name": "Phone", "price": 800 },
  { "id": 3, "name": "Headphones", "price": 150 }
]
```

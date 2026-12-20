# E-Commerce Product and Order Management API

A Java 17 / Spring Boot REST backend using Spring MVC, Spring Data JPA, Hibernate, Spring Security, JWT, and SQLite. It provides public catalog browsing, customer registration/profile/cart/checkout, and administrator APIs for catalog, inventory, customer, order, and sales management.

## Requirements

- Java 17+
- Maven 3.9+
- SQLite (the application creates `ecommerce.db` in the project directory)

## Configure and run

1. Set the required environment variables:

   ```powershell
   $rng = [Security.Cryptography.RandomNumberGenerator]::Create()
   $key = New-Object byte[] 32
   $rng.GetBytes($key)
   $env:JWT_SECRET = [Convert]::ToBase64String($key)
   $rng.Dispose()
   $env:ADMIN_EMAIL = "admin@example.com"
   $env:ADMIN_PASSWORD = "replace-with-a-unique-password-of-at-least-12-characters"
   ```

   `JWT_SECRET` must be a base64-encoded random key containing at least 32 bytes. Never commit secrets. Setting both admin variables bootstraps the first administrator; the admin account is not created when they are absent.
2. Run `mvn spring-boot:run` from the project directory. SQLite creates `ecommerce.db` automatically.
3. Open Swagger UI at `http://localhost:7659/swagger-ui.html`. Set `Authorization: Bearer <token>` using the **Authorize** control.

The development default is `DDL_AUTO=update`. For deployments, apply reviewed database migrations and use `DDL_AUTO=validate`; do not rely on Hibernate schema updates for production. Other settings include `DB_URL` (defaults to the local SQLite file), `PORT`, `JWT_EXPIRATION_MS`, and `UPLOAD_DIR`. SQLite allows one writer at a time; it is intended here for local/small deployments rather than high-concurrency production use.

### Docker Compose

Copy `.env.example` to `.env`, replace the JWT key and admin password, then run `docker compose up --build`. The SQLite database and uploaded images are stored in persistent Docker volumes.

## Authentication and authorization

- `POST /api/auth/register` always creates a `ROLE_CUSTOMER`; clients cannot assign themselves admin access.
- `POST /api/auth/login` returns a signed bearer token. Passwords are BCrypt-hashed.
- Product and category reads and product-image reads are public. Mutations, inventory, customer administration, order status changes, and reports require `ROLE_ADMIN`.
- Customer cart, address, order, and payment access is scoped to the authenticated customer.
- JWTs are stateless and expire after `JWT_EXPIRATION_MS` (24 hours by default). Logout is client-side token disposal; use a short expiry if immediate revocation is required.
- Online payment gateway processing is not configured. Checkout creates a payment record; COD and online payment records stay `PENDING` until a trusted payment-provider integration updates them. No endpoint lets a client claim payment success.

## API overview

| Area | Routes |
|---|---|
| Auth/profile | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET/PUT /api/auth/profile`, `PUT /api/auth/password` |
| Products | `GET /api/products` (search, categoryId, minPrice, maxPrice, Pageable sorting), `GET /api/products/{id}`, admin `POST/PUT/DELETE /api/products[/{id}]`, admin multipart `POST /api/products/images` |
| Categories | `GET /api/categories`; admin `POST/PUT/DELETE /api/categories[/{id}]` |
| Cart | `POST /api/cart/add`, `GET /api/cart`, `PUT /api/cart/update/{id}`, `DELETE /api/cart/remove/{id}`, `DELETE /api/cart` |
| Addresses | `POST/GET /api/addresses` (customer-owned shipping addresses) |
| Orders | `POST /api/orders/place`, `GET /api/orders`, `GET /api/orders/{id}`, admin `PUT /api/orders/{id}/status`, owner/admin `PUT /api/orders/{id}/cancel` |
| Payments | `POST /api/payments` returns the order's existing payment record when the method matches; `GET /api/payments/{id}` |
| Admin | `/api/admin/customers`, `/api/admin/inventory`, `/api/reports` |
| Reports | Admin `GET /api/reports/daily-sales`, `/weekly-sales`, `/monthly-sales`, `/total-revenue`, `/best-selling-products`, `/inventory`, `/customers/{customerId}/orders` |

Product image uploads accept JPEG and PNG up to 5 MB and return a relative `imageUrl` to include when creating/updating a product. Product listing uses standard Spring pagination (`page`, `size`, `sort`); maximum page size is 100. Sales periods use UTC.

### Checkout behavior

Create a customer-owned address, add products to the cart, then place an order:

```json
{
  "addressId": 1,
  "paymentMethod": "CASH_ON_DELIVERY"
}
```

Checkout validates current stock, captures line prices and the shipping address, creates a UUID order number and payment record, decrements product/inventory quantities, and clears the cart in one transaction. SQLite serializes database writes; for higher-concurrency deployments, use a database with row-level locking. Cancellation is allowed only before shipment and restores stock transactionally. Admin status changes must follow `PENDING → CONFIRMED → PROCESSING → SHIPPED → OUT_FOR_DELIVERY → DELIVERED`.

## Tables

Hibernate maps `users`, `roles`, `user_roles`, `products`, `categories`, `carts`, `cart_items`, `orders`, `order_items`, `payments`, `addresses`, and `inventory`; foreign keys and uniqueness constraints enforce ownership and relationships.

## Postman

Import `postman/E-Commerce API.postman_collection.json`. Set the collection's `baseUrl`, register/login and copy the returned token to `token`; use admin credentials for admin requests. For checkout, create an address and use its ID before placing an order.

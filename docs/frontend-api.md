# Frontend API Documentation

This documentation outlines the API endpoints available for frontend developers. The API is built with Express and uses Supabase/Prisma for data persistence.

**Base URL**: `http://localhost:3001` (or your deployed URL)

## Authentication (`/api/auth`)

### Login
Authenticates a user (Admin, Manager, Vendor, or Customer).

- **Endpoint**: `POST /api/auth/login`
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "password123"
  }
  ```
- **Response**:
  ```json
  {
    "user": {
      "id": "cuid...",
      "firstName": "John",
      "lastName": "Doe",
      "email": "user@example.com",
      "role": "CUSTOMER" | "VENDOR" | "MANAGER" | "ADMIN",
      "status": "ACTIVE"
    },
    "accessToken": "jwt_token...",
    "refreshToken": "jwt_token...",
    "redirectPath": "/dashboard",
    // If Vendor:
    "vendor": {
      "id": "vendor_id...",
      "status": "APPROVED",
      "emailVerified": true
    }
  }
  ```

### Register Vendor
Registers a new vendor account.

- **Endpoint**: `POST /api/auth/register-vendor`
- **Body**:
  ```json
  {
    "supabaseUserId": "uuid...", // ID from Supabase Auth if used on client, or custom ID
    "firstName": "Jane",
    "lastName": "Doe",
    "email": "jane@shop.com",
    "phone": "1234567890",
    "shopName": "Jane's Salon",
    "description": "Best salon in town",
    "address": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001",
    "latitude": 40.7128,
    "longitude": -74.0060,
    "servicesOffered": ["Hair", "Nails"],
    "operatingHours": {
      "monday": { "open": "09:00", "close": "18:00" }
      // ... other days
    }
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "vendor": {
      "id": "vendor_id...",
      "status": "PENDING_APPROVAL"
    }
  }
  ```

### Register Customer
Registers a new customer account.

- **Endpoint**: `POST /api/auth/register-customer`
- **Body**:
  ```json
  {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "password": "securepassword",
    "phone": "1234567890"
  }
  ```
- **Response**:
  ```json
  {
    "message": "Customer registration successful",
    "user": { ... },
    "profile": { "role": "CUSTOMER" }
  }
  ```

---

## Customer (`/api/customer`)
*Requires Authentication (`Authorization: Bearer <token>`) and `CUSTOMER` role.*

### Get Profile
- **Endpoint**: `GET /api/customer/profile`
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "id": "...",
      "firstName": "...",
      "email": "...",
      "addresses": [ ... ],
      "_count": { "bookings": 5, "payments": 5 }
    }
  }
  ```

### Manage Addresses
- **Get All**: `GET /api/customer/addresses`
- **Create**: `POST /api/customer/addresses`
  - Body: `{ "type": "HOME", "street": "...", "city": "...", "zipCode": "...", "isDefault": true }`
- **Update**: `PUT /api/customer/addresses/:id`
- **Delete**: `DELETE /api/customer/addresses/:id`

### Search Vendors
- **Endpoint**: `GET /api/customer/vendors/search`
- **Query Params**: `page`, `limit`, `search`, `category`, `date`, `time`
- **Response**: List of vendors with ratings and services.

### Get Vendor Details
- **Endpoint**: `GET /api/customer/vendors/:id`
- **Response**: Vendor profile, services, reviews, and availability.

### Check Availability
- **Endpoint**: `GET /api/customer/vendors/:id/availability`
- **Query Params**: `date` (YYYY-MM-DD)
- **Response**: List of available slots.

---

## Bookings (`/api/bookings`)
*Requires Authentication.*

### Create Booking
Supports both direct vendor booking and catalog service booking.

- **Endpoint**: `POST /api/bookings`
- **Body**:
  ```json
  {
    "customerId": "...", // Optional if authenticated
    "vendorId": "...", // Required for direct booking
    "catalogServiceIds": ["..."], // Required for catalog flow
    "scheduledDate": "2023-12-25",
    "scheduledTime": "10:00",
    "addressId": "...",
    "services": [ // For direct vendor booking
      { "id": "service_id", "quantity": 1 }
    ],
    "productSelections": [ // Optional products
      { "productCatalogId": "...", "quantity": 1 }
    ]
  }
  ```
- **Response**:
  ```json
  {
    "message": "Booking created successfully",
    "booking": { ... }
  }
  ```

### Get User Bookings
- **Endpoint**: `GET /api/bookings/user/:userId`
- **Query Params**: `status`, `limit`, `offset`

### Get Booking Details
- **Endpoint**: `GET /api/bookings/:id`

### Update Status
- **Endpoint**: `PATCH /api/bookings/:id/status`
- **Body**: `{ "status": "CANCELLED" }`

### Cancel Booking
- **Endpoint**: `PATCH /api/bookings/:id/cancel`
- **Body**: `{ "reason": "Change of plans" }`

---

## Catalog (`/api/catalog`)
*Public access for GET requests.*

### Get Services
- **Endpoint**: `GET /api/catalog/services`
- **Query Params**: `search`, `includeProducts`
- **Response**: List of global catalog services.

### Get Products
- **Endpoint**: `GET /api/catalog/products`
- **Query Params**: `search`, `category`
- **Response**: List of global catalog products.

---

## Vendor (`/api/vendor`)
*Requires Authentication and `VENDOR` role.*

### Get Profile
- **Endpoint**: `GET /api/vendor/:vendorId/profile`
- **Response**: Vendor profile with stats (revenue, bookings).

### Get Services
- **Endpoint**: `GET /api/vendor/:vendorId/services`
- **Response**: List of services offered by the vendor.

### Create Service
- **Endpoint**: `POST /api/vendor/:vendorId/services`
- **Body**: `{ "name": "...", "price": 50, "duration": 60, "categoryId": "..." }`

### Get Appointments
- **Endpoint**: `GET /api/vendor/:vendorId/appointments`
- **Query Params**: `status`, `limit`

### Get Revenue Stats
- **Endpoint**: `GET /api/vendor/:vendorId/revenue`
- **Query Params**: `range` (week, month, year)

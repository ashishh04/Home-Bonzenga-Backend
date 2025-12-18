# Frontend API Documentation

This documentation details the API endpoints, request schemas, and response types for the frontend application.

## Base URL
All API requests should be made to: `http://localhost:3001/api` (or your deployed server URL)

## Authentication
Most endpoints require authentication using a JWT token.
Include the token in the `Authorization` header:
`Authorization: Bearer <your_access_token>`

## Error Handling
Standard HTTP status codes are used:
- `200`: Success
- `201`: Created
- `400`: Bad Request (Validation error)
- `401`: Unauthorized (Missing or invalid token)
- `403`: Forbidden (Insufficient permissions)
- `404`: Not Found
- `500`: Internal Server Error

## Endpoints

### 1. Authentication (`/auth`)

#### Login
- **Method:** `POST`
- **URL:** `/auth/login`
- **Body:**
  ```json
  {
    "email": "user@example.com", // required, valid email
    "password": "password123"    // required
  }
  ```
- **Response (Success):**
  ```json
  {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "CUSTOMER" // or VENDOR, ADMIN, MANAGER
    },
    "accessToken": "jwt_token_string",
    "refreshToken": "jwt_token_string",
    "redirectPath": "/customer"
  }
  ```

#### Register Customer
- **Method:** `POST`
- **URL:** `/auth/register-customer`
- **Body:**
  ```json
  {
    "firstName": "John", // required
    "lastName": "Doe",   // required
    "email": "user@example.com", // required
    "password": "password123",   // required
    "phone": "+1234567890"       // optional
  }
  ```
- **Response (Success):**
  ```json
  {
    "message": "Customer registration successful",
    "user": {
      "id": "uuid",
      "firstName": "John",
      "lastName": "Doe",
      "email": "user@example.com",
      "role": "CUSTOMER"
    }
  }
  ```

#### Register Vendor
- **Method:** `POST`
- **URL:** `/auth/register-vendor`
- **Body:**
  ```json
  {
    "supabaseUserId": "uuid", // required (from Supabase Auth)
    "firstName": "Jane",      // required
    "lastName": "Smith",      // required
    "email": "vendor@example.com", // required
    "phone": "+1987654321",    // required
    "shopName": "Jane's Salon", // required
    "description": "Best salon in town",
    "address": "123 Main St",
    "city": "Metropolis",
    "state": "NY",
    "zipCode": "10001",
    "latitude": 40.7128,
    "longitude": -74.0060,
    "servicesOffered": ["Hair", "Nails"], // optional, for audit log
    "operatingHours": { // optional
      "monday": {"open": "09:00", "close": "18:00"},
      // ... other days
    }
  }
  ```
- **Response (Success):**
  ```json
  {
    "success": true,
    "vendor": {
      "id": "uuid",
      "status": "PENDING_APPROVAL"
    }
  }
  ```

### 2. Customer (`/customer`)

#### Get Profile
- **Method:** `GET`
- **URL:** `/customer/profile`
- **Headers:** `Authorization: Bearer <token>`
- **Response:**
  ```json
  {
    "success": true,
    "data": {
      "id": "uuid",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com",
      "phone": "+1234567890",
      "avatar": "url_string",
      "createdAt": "iso_date_string",
      "addresses": [
        {
          "id": "uuid",
          "street": "123 St",
          "city": "City",
          "isDefault": true
          // ...
        }
      ],
      "_count": {
        "bookings": 5,
        "payments": 5
      }
    }
  }
  ```

#### Update Profile
- **Method:** `PUT`
- **URL:** `/customer/profile`
- **Headers:** `Authorization: Bearer <token>`
- **Body:**
  ```json
  {
    "firstName": "John",
    "lastName": "Doe",
    "phone": "+1234567890",
    "avatar": "url_string"
  }
  ```
- **Response:** Updated user object.

#### Search Vendors
- **Method:** `GET`
- **URL:** `/customer/vendors/search`
- **Query Params:**
  - `page`: number (default 1)
  - `limit`: number (default 10)
  - `category`: string (optional)
  - `search`: string (optional, search by name or description)
- **Response:**
  ```json
  {
    "success": true,
    "data": [
      {
        "id": "uuid",
        "shopName": "Salon Name",
        "avgRating": 4.5,
        "reviewCount": 10,
        "services": [/*...*/]
        // ... vendor details
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 50,
      "pages": 5
    }
  }
  ```

#### Create Booking
- **Method:** `POST`
- **URL:** `/customer/bookings`
- **Headers:** `Authorization: Bearer <token>`
- **Body:**
  ```json
  {
    "vendorId": "uuid",         // required
    "scheduledDate": "2023-10-27", // required, YYYY-MM-DD
    "scheduledTime": "14:00",      // required, HH:MM
    "addressId": "uuid",        // required
    "notes": "Gate code 1234",  // optional
    "services": [               // required
      {
        "serviceId": "uuid",
        "quantity": 1
      }
    ]
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "data": {
      "id": "uuid",
      "status": "PENDING",
      "total": 100.00,
      // ... booking details
    }
  }
  ```

### 3. Bookings (`/bookings`) - General/Legacy

#### Create Booking (Flexible)
- **Method:** `POST`
- **URL:** `/bookings`
- **Headers:** `Authorization: Bearer <token>`
- **Body:**
  ```json
  {
    "customerId": "uuid", // optional if token provided
    "vendorId": "uuid",   // required for vendor flow
    "catalogServiceIds": ["uuid"], // required for catalog flow
    "services": [ // required for vendor flow
       { "id": "uuid", "quantity": 1 }
    ],
    "products": [ // optional
       { "productCatalogId": "uuid", "quantity": 1 }
    ],
    "scheduledDate": "2023-10-27",
    "scheduledTime": "14:00",
    "addressId": "uuid", // optional if address object provided
    "address": { // optional if addressId provided
       "street": "123 St",
       "city": "City",
       "zipCode": "12345"
    },
    "paymentMethod": "ONLINE" // default ONLINE
  }
  ```
- **Response:**
  ```json
  {
    "message": "Booking created successfully",
    "booking": { /* full booking object */ }
  }
  ```

#### Get Booking Details
- **Method:** `GET`
- **URL:** `/bookings/:id`
- **Headers:** `Authorization: Bearer <token>`
- **Response:**
  ```json
  {
    "booking": {
      "id": "uuid",
      "status": "PENDING",
      "items": [/*...*/],
      "products": [/*...*/],
      "customer": { /*...*/ },
      "vendor": { /*...*/ }
    }
  }
  ```

#### Update Booking Status
- **Method:** `PATCH`
- **URL:** `/bookings/:id/status`
- **Headers:** `Authorization: Bearer <token>`
- **Body:**
  ```json
  {
    "status": "CONFIRMED" // see valid statuses below
  }
  ```
  **Valid Statuses:** `PENDING`, `AWAITING_MANAGER`, `AWAITING_VENDOR_RESPONSE`, `CONFIRMED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`, `REFUNDED`

### 4. Vendors Public (`/vendors`)

#### Get Public Vendor Details
- **Method:** `GET`
- **URL:** `/vendors/:id`
- **Response:**
  ```json
  {
    "vendor": {
      "id": "uuid",
      "name": "Shop Name",
      "description": "...",
      "categories": ["Hair", "Nails"],
      "images": [],
      "workingHours": { /*...*/ }
    },
    "services": [
      {
        "id": "uuid",
        "name": "Haircut",
        "price": 50,
        "duration": 30,
        "category": "Hair"
      }
    ],
    "products": [ /*...*/ ],
    "beauticians": [ /*...*/ ]
  }
  ```

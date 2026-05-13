# Cloud Vendor REST API with JWT Authentication

A Spring Boot REST API application for managing cloud vendors with JWT-based authentication.

## Features

- ✅ **JWT Authentication** - Secure token-based authentication
- ✅ **REST API** - CRUD operations for cloud vendors
- ✅ **Role-based Access Control** - ADMIN and USER roles
- ✅ **Advanced Filtering** - Search, filter by status/role, date range filtering
- ✅ **Pagination** - Paginated responses with sorting
- ✅ **Validation** - Input validation with constraints
- ✅ **Exception Handling** - Comprehensive error handling

## Technology Stack

- **Java 17**
- **Spring Boot 4.0.6**
- **Spring Security**
- **JWT (JJWT 0.12.3)**
- **Maven**
- **Jakarta Validation**

## Project Structure

```
src/main/java/com/thinkconstructive/rest_demo/
├── controller/
│   ├── AuthController.java      # Authentication endpoints
│   ├── CloudVendorController.java # Vendor CRUD operations
│   └── RestExceptionHandler.java  # Global exception handling
├── model/
│   ├── CloudVendor.java         # Vendor entity
│   ├── CloudVendorStatus.java   # Vendor status enum
│   ├── User.java                # User model
│   └── UserRole.java            # User role enum
├── service/
│   └── CloudVendorService.java  # Business logic
├── security/
│   ├── JwtTokenProvider.java    # JWT token generation & validation
│   ├── JwtAuthenticationFilter.java # JWT filter
│   ├── SecurityConfig.java      # Spring Security configuration
│   └── JwtException classes     # JWT custom exceptions
├── api/
│   ├── AuthResponse.java        # Auth response DTO
│   ├── LoginRequest.java        # Login request DTO
│   └── PagedResponse.java       # Paginated response DTO
└── RestDemoApplication.java     # Main application class
```

## Getting Started

### Prerequisites
- Java 17 or higher
- Maven 3.6+
- Postman (for API testing)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/rest-demo.git
cd rest-demo
```

2. **Build the project**
```bash
mvn clean install
```

3. **Run the application**
```bash
mvn spring-boot:run
```

The server will start on `http://localhost:8080`

## API Endpoints

### Authentication (No token required)

**Login**
```
POST /v1/auth/login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "password"
}
```

**Demo Credentials:**
- Admin: `admin@example.com` / `password` → Role: ADMIN
- User: `user@example.com` / `password` → Role: USER

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "userId": "admin",
  "email": "admin@example.com",
  "role": "ADMIN",
  "expiresIn": 3600000
}
```

**Validate Token**
```
GET /v1/auth/validate
Authorization: Bearer <token>
```

**Refresh Token**
```
POST /v1/auth/refresh
Authorization: Bearer <token>
```

### Vendor Operations (Token required)

**Get All Vendors**
```
GET /v1/vendors?page=0&size=10&status=ACTIVE&search=vinay&role=ADMIN&sort=vendorName,asc
Authorization: Bearer <token>
```

**Get Vendor by ID**
```
GET /v1/vendors/{vendorId}
Authorization: Bearer <token>
```

**Create Vendor** (ADMIN ONLY)
```
POST /v1/vendors
Authorization: Bearer <token>
Content-Type: application/json

{
  "vendorId": "v6",
  "vendorName": "New Vendor",
  "vendorAddress": "City",
  "vendorContact": "9999999999",
  "email": "vendor@example.com",
  "status": "ACTIVE",
  "role": "SELLER"
}
```

**Update Vendor** (ADMIN ONLY)
```
PUT /v1/vendors/{vendorId}
Authorization: Bearer <token>
Content-Type: application/json

{
  "vendorName": "Updated Name",
  "vendorAddress": "Updated City",
  "vendorContact": "8888888888",
  "email": "updated@example.com",
  "status": "ACTIVE",
  "role": "BUYER"
}
```

**Delete Vendor** (ADMIN ONLY)
```
DELETE /v1/vendors/{vendorId}
Authorization: Bearer <token>
```

## Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | int | 0 | Page number (0-based) |
| size | int | 10 | Page size (1-100) |
| search | string | - | Search by vendor name, address, contact, or email |
| status | enum | - | Filter by status (ACTIVE, INACTIVE, SUSPENDED, DELETED) |
| role | enum | - | Filter by role (ADMIN, USER, GUEST, BUYER, SELLER) |
| sort | string | vendorName,asc | Sort field and direction |

## Sample Data

The application comes with pre-loaded sample vendors:
- **v1**: Vinay Reddy (ADMIN) - Active
- **v2**: Rakesh (USER) - Inactive
- **v3**: Virat Kohli (SELLER) - Active
- **v4**: KL Rahul (BUYER) - Suspended
- **v5**: Srilatha (GUEST) - Deleted

## Postman Collection

A Postman collection is available: `CloudVendor-API-JWT.postman_collection.json`

**To import:**
1. Open Postman
2. File → Import
3. Select the collection file
4. All endpoints are pre-configured with variables

## Security

- JWT tokens are valid for 1 hour
- Tokens must be included in the `Authorization` header as `Bearer <token>`
- ADMIN role is required for create, update, and delete operations
- Invalid or expired tokens will return 401 Unauthorized

## Error Handling

Common HTTP Status Codes:
- `200 OK` - Successful request
- `201 Created` - Resource created successfully
- `204 No Content` - Resource deleted successfully
- `400 Bad Request` - Invalid input data
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - User lacks required permissions
- `404 Not Found` - Resource not found
- `500 Internal Server Error` - Server error

## Testing

Run tests with:
```bash
mvn test
```

## Deployment

To build for production:
```bash
mvn clean package
```

This creates an executable JAR in the `target/` directory.

To run the JAR:
```bash
java -jar target/rest-demo-0.0.1-SNAPSHOT.jar
```

## Configuration

Key properties in `application.properties`:
```properties
server.port=8080
spring.application.name=rest-demo
jwt.secret=your-secret-key-here
jwt.expiration=3600000
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

Created by: Ganesh  
Email: ganesh@example.com

## Support

For support, email support@example.com or open an issue on GitHub.

---

**Happy Coding!** 🚀

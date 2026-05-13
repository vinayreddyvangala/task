# JWT Authentication - Quick Start Guide

This guide shows you how to quickly test and use the JWT authentication middleware.

## Prerequisites

- Spring Boot application running on `http://localhost:8081`
- Maven build completed
- `curl` or Postman installed

## Quick Start

### 1. Build and Run the Application

```bash
cd rest-demo
mvn clean package
mvn spring-boot:run
```

The application will start on `http://localhost:8081`

### 2. Login and Get JWT Token

```bash
curl -X POST http://localhost:8081/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"password"}'
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb2huIiwiZW1haWwiOiJqb2huQGV4YW1wbGUuY29tIiwicm9sZSI6IkFETUlOIiwiaWF0IjoxNjA0MDAwMDAwLCJleHAiOjE2MDQwMDM2MDB9.abc123xyz",
  "type": "Bearer",
  "userId": "john",
  "email": "john@example.com",
  "role": "ADMIN",
  "expiresIn": 3600000
}
```

Save the `token` value - you'll use it for protected endpoints.

### 3. Access Protected Endpoints with Token

Use the token in the `Authorization: Bearer <token>` header:

```bash
# Get current user profile
curl -X GET http://localhost:8081/v1/me \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb2huIiwiZW1haWwiOiJqb2huQGV4YW1wbGUuY29tIiwicm9sZSI6IkFETUlOIiwiaWF0IjoxNjA0MDAwMDAwLCJleHAiOjE2MDQwMDM2MDB9.abc123xyz"
```

**Response:**
```json
{
  "userId": "john",
  "email": "john@example.com",
  "role": "ADMIN",
  "message": "User information retrieved successfully"
}
```

### 4. Access Vendor API with JWT Token

```bash
curl -X GET http://localhost:8081/v1/vendors \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb2huIiwiZW1haWwiOiJqb2huQGV4YW1wbGUuY29tIiwicm9sZSI6IkFETUlOIiwiaWF0IjoxNjA0MDAwMDAwLCJleHAiOjE2MDQwMDM2MDB9.abc123xyz"
```

### 5. Validate Token

Check if your current token is still valid:

```bash
curl -X GET http://localhost:8081/v1/auth/validate \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb2huIiwiZW1haWwiOiJqb2huQGV4YW1wbGUuY29tIiwicm9sZSI6IkFETUlOIiwiaWF0IjoxNjA0MDAwMDAwLCJleHAiOjE2MDQwMDM2MDB9.abc123xyz"
```

**Response:**
```
Token is valid
```

### 6. Refresh Token

Generate a new token before current one expires:

```bash
curl -X POST http://localhost:8081/v1/auth/refresh \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb2huIiwiZW1haWwiOiJqb2huQGV4YW1wbGUuY29tIiwicm9sZSI6IkFETUlOIiwiaWF0IjoxNjA0MDAwMDAwLCJleHAiOjE2MDQwMDM2MDB9.abc123xyz"
```

**Response:** New token with updated expiration time

## Common Error Responses

### 401 Unauthorized - Invalid Token
```bash
curl -X GET http://localhost:8081/v1/vendors \
  -H "Authorization: Bearer invalid_token"
```

**Response:**
```json
{
  "error": "JWT token signature validation failed",
  "errorCode": "TOKEN_INVALID",
  "status": 401
}
```

### 401 Unauthorized - Missing Token
```bash
curl -X GET http://localhost:8081/v1/vendors
```

**Response:** Endpoint works because Authorization header is optional in the filter.
To make it mandatory, modify the filter's `shouldNotFilter()` method or add additional validation.

### 401 Unauthorized - Expired Token
After token expiration time passes:

```bash
curl -X GET http://localhost:8081/v1/vendors \
  -H "Authorization: Bearer <expired_token>"
```

**Response:**
```json
{
  "error": "JWT token has expired",
  "errorCode": "TOKEN_EXPIRED",
  "status": 401
}
```

### 400 Bad Request - Invalid Credentials
```bash
curl -X POST http://localhost:8081/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"wrong_password"}'
```

**Response:**
```json
{
  "error": "Invalid credentials"
}
```

## Using with Postman

### 1. Create Login Request
- **Method:** POST
- **URL:** http://localhost:8081/v1/auth/login
- **Headers:** Content-Type: application/json
- **Body (raw JSON):**
```json
{
  "email": "john@example.com",
  "password": "password"
}
```

### 2. Import the Postman Environment
- Import `JWT-Postman-Environment.postman_environment.json` into Postman.
- Select the `JWT Auth Environment` environment.
- The environment includes:
  - `base_url` = `http://localhost:8081`
  - `jwt_token` = ``
  - `email` = `admin@example.com`
  - `password` = `password`

### 3. Import Admin/User Sample Requests
- Import `JWT-Admin-User-Samples.postman_collection.json`.
- The sample collection includes:
  - `Login as Admin`
  - `Login as User`
  - `Get Vendors (protected)`
  - `Create Vendor (admin only)`

### 4. Save Token to Postman Variable
In the **Tests** tab of your login request, add:
```javascript
var jsonData = pm.response.json();
pm.environment.set("jwt_token", jsonData.token);
```

### 5. Use Token in Protected Requests
- **Method:** GET
- **URL:** `{{base_url}}/v1/vendors`
- **Headers:** 
  - Key: Authorization
  - Value: `Bearer {{jwt_token}}`

Postman will automatically replace `{{jwt_token}}` with your saved token.

## Shell Script Example

Create `test_jwt.sh` to automate testing:

```bash
#!/bin/bash

BASE_URL="http://localhost:8081"

# 1. Login
echo "1. Logging in..."
LOGIN_RESPONSE=$(curl -s -X POST $BASE_URL/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"vangalavinayreddy@gmail.com","password":"Stackly"}')

echo "Login Response:"
echo $LOGIN_RESPONSE | jq '.'

# Extract token
TOKEN=$(echo $LOGIN_RESPONSE | jq -r '.token')
echo "Token: $TOKEN"

# 2. Get user profile
echo -e "\n2. Getting user profile..."
curl -s -X GET $BASE_URL/v1/me \
  -H "Authorization: Bearer $TOKEN" | jq '.'

# 3. Get vendors
echo -e "\n3. Getting vendors..."
curl -s -X GET $BASE_URL/v1/vendors \
  -H "Authorization: Bearer $TOKEN" | jq '.'

# 4. Validate token
echo -e "\n4. Validating token..."
curl -s -X GET $BASE_URL/v1/auth/validate \
  -H "Authorization: Bearer $TOKEN"
```

Run with:
```bash
chmod +x test_jwt.sh
./test_jwt.sh
```

## Testing Demo User Credentials

The demo login endpoint accepts:
- **Email:** Any email address
- **Password:** `password` (hardcoded for demo)

Examples:
```bash
# All these will work with password "password"
curl -X POST http://localhost:8081/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@company.com","password":"password"}'

curl -X POST http://localhost:8081/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"Stackly@company.org","password":"Vinayreddy"}'
```

**In production:** Replace the hardcoded authentication with actual database lookup and password hashing.

## Accessing User Info in Code

In your controllers and services:

```java
import com.thinkconstructive.rest_demo.security.SecurityContextUtil;

@GetMapping("/{vendorId}")
public ResponseEntity<CloudVendor> getVendorById(@PathVariable String vendorId) {
    // Get authenticated user info
    String userId = SecurityContextUtil.getCurrentUserId();
    String email = SecurityContextUtil.getCurrentUserEmail();
    String role = SecurityContextUtil.getCurrentUserRole();
    
    logger.info("User {} accessed vendor {}", userId, vendorId);
    
    // ... rest of your logic
}
```

## Configuration

Edit `src/main/resources/application.properties`:

```properties
# JWT Secret (must be at least 32 characters)
jwt.secret=mySecretKeyThatMustBeAtLeast256BitsForHS256Algorithm1234567890

# Token expiration in milliseconds (1 hour = 3600000)
jwt.expiration=3600000
```

## Next Steps

1. ✅ Test JWT authentication with the quick start commands above
2. Replace demo authentication with real database queries
3. Implement proper password hashing (BCrypt, Argon2)
4. Add role-based access control (RBAC) to protected endpoints
5. Configure HTTPS for production
6. Store JWT secret in environment variables
7. Implement refresh token mechanism
8. Add rate limiting to login endpoint
9. Set up audit logging for authentication events
10. Configure CORS for frontend integration

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Token always invalid | Check jwt.secret is at least 32 characters |
| Application won't start | Ensure pom.xml has jjwt dependencies |
| Filter not intercepting requests | Check SecurityConfig is registered as @Configuration |
| UserInfo is null in controller | Ensure Authorization header with Bearer token is sent |
| "Password is always wrong" | Demo accepts exactly "password" string |

For more details, see [JWT_MIDDLEWARE_GUIDE.md](JWT_MIDDLEWARE_GUIDE.md)

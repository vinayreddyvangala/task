## JWT Authentication Middleware Guide

This document explains how to use the JWT authentication middleware in your Spring Boot REST API.

### Overview

The JWT authentication middleware provides:
- JWT token generation and validation
- User information extraction from tokens
- Automatic request enrichment with user context
- Comprehensive error handling for token issues
- Protected route configuration

### Components

#### 1. JWT Token Provider (`JwtTokenProvider`)
Handles all JWT operations:
- **Token Generation**: `generateToken(userId, email, role)`
- **Token Validation**: `validateToken(token)`
- **Claims Extraction**: `getUserIdFromToken()`, `getEmailFromToken()`, `getRoleFromToken()`
- **Header Extraction**: `extractTokenFromHeader(authorizationHeader)`

#### 2. JWT Authentication Filter (`JwtAuthenticationFilter`)
OncePerRequestFilter implementation that:
- Intercepts incoming requests
- Extracts JWT token from Authorization header
- Validates token signature and expiration
- Attaches user information to request attributes
- Handles JWT exceptions with proper error responses

#### 3. Security Context Utility (`SecurityContextUtil`)
Provides access to user information within controller/service methods:
```java
UserInfo userInfo = SecurityContextUtil.getCurrentUserInfo();
String userId = SecurityContextUtil.getCurrentUserId();
String email = SecurityContextUtil.getCurrentUserEmail();
String role = SecurityContextUtil.getCurrentUserRole();
```

#### 4. Custom Exceptions
- **JwtTokenExpiredException**: Token has expired
- **JwtTokenInvalidException**: Token signature or format is invalid
- **JwtTokenMissingException**: Token not provided in request
- **JwtException**: Generic JWT error

#### 5. Authentication Controller (`AuthController`)
Provides public endpoints:
- **POST /v1/auth/login**: Generate JWT token
- **GET /v1/auth/validate**: Validate current token
- **POST /v1/auth/refresh**: Generate new token

### Usage Examples

#### 1. Get JWT Token (Login)

```bash
curl -X POST http://localhost:8081/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password"}'
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "type": "Bearer",
  "userId": "user",
  "email": "user@example.com",
  "role": "ADMIN",
  "expiresIn": 3600000
}
```

#### 2. Access Protected Routes

Include the token in the Authorization header with "Bearer " prefix:

```bash
curl -X GET http://localhost:8081/v1/vendors \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
```

#### 3. Access User Information in Controller

```java
@GetMapping("/{vendorId}")
public ResponseEntity<CloudVendor> getVendorById(@PathVariable String vendorId) {
    // Get user info from request context
    UserInfo userInfo = SecurityContextUtil.getCurrentUserInfo();
    String userId = SecurityContextUtil.getCurrentUserId();
    
    // Use user info for authorization checks or logging
    logger.info("User {} accessed vendor {}", userId, vendorId);
    
    return vendorService.findById(vendorId)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
}
```

#### 4. Validate Token

```bash
curl -X GET http://localhost:8081/v1/auth/validate \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
```

#### 5. Refresh Token

```bash
curl -X POST http://localhost:8081/v1/auth/refresh \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
```

### Configuration

Edit `application.properties` to customize JWT settings:

```properties
# JWT Secret Key (minimum 32 characters for HS256)
jwt.secret=mySecretKeyThatMustBeAtLeast256BitsForHS256Algorithm1234567890

# Token expiration in milliseconds (3600000 = 1 hour)
jwt.expiration=3600000
```

### Protected vs Public Routes

The filter automatically skips validation for public routes:
- `/v1/auth/*` - Authentication endpoints
- `/swagger-ui/*` - Swagger documentation
- `/v3/api-docs/*` - OpenAPI documentation
- `/actuator/health/*` - Health check endpoint

To add more public routes, modify the `shouldNotFilter()` method in `JwtAuthenticationFilter`:

```java
@Override
protected boolean shouldNotFilter(HttpServletRequest request) throws ServletException {
    String path = request.getRequestURI();
    return path.startsWith("/v1/auth/") || 
           path.startsWith("/swagger-ui") ||
           path.startsWith("/public/");  // Add your public paths here
}
```

### Error Responses

#### Missing or Invalid Token
```json
{
  "error": "JWT token signature validation failed",
  "errorCode": "TOKEN_INVALID",
  "status": 401
}
```

#### Expired Token
```json
{
  "error": "JWT token has expired",
  "errorCode": "TOKEN_EXPIRED",
  "status": 401
}
```

#### Missing Authorization Header
```json
{
  "error": "Invalid Authorization header format",
  "errorCode": "TOKEN_INVALID",
  "status": 401
}
```

### Security Best Practices

1. **Secret Key Management**
   - Never hardcode JWT secret in production
   - Use environment variables: `jwt.secret=${JWT_SECRET:defaultSecret}`
   - Store in secure vault (AWS Secrets Manager, HashiCorp Vault, etc.)

2. **HTTPS Only**
   - Always transmit tokens over HTTPS in production
   - Configure `server.ssl.*` in application.properties

3. **Token Expiration**
   - Keep token expiration short (1 hour recommended)
   - Implement refresh token mechanism for long-lived sessions

4. **CORS Configuration**
   - If frontend is on different domain, configure CORS appropriately
   - Only allow trusted origins

5. **Rate Limiting**
   - Implement rate limiting on /login endpoint to prevent brute force
   - Use Spring Cloud Gateway or similar

6. **Logging**
   - Log authentication events for audit trail
   - Never log sensitive information (passwords, tokens)

### Request Attributes

When a valid token is processed, the following attributes are attached to the request:
- `userInfo` - Full UserInfo object
- `userId` - User ID string
- `userEmail` - User email string
- `userRole` - User role string

Access them using:
```java
UserInfo userInfo = (UserInfo) request.getAttribute("userInfo");
String userId = (String) request.getAttribute("userId");
```

Or use the convenient utility class:
```java
UserInfo userInfo = SecurityContextUtil.getCurrentUserInfo();
```

### Advanced: Custom Role-Based Access Control

Extend the filter to check user roles:

```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, 
        FilterChain filterChain) throws ServletException, IOException {
    // ... existing validation code ...
    
    String role = jwtTokenProvider.getRoleFromToken(token);
    
    // Check if user has required role for this endpoint
    if (requiresRole(request.getRequestURI(), role)) {
        // Allow or deny based on role
    }
}
```

### Testing

Example test for JWT filter:

```java
@Test
public void testValidToken() {
    String token = jwtTokenProvider.generateToken("user1", "user@example.com", "ADMIN");
    
    mockMvc.perform(get("/v1/vendors")
            .header("Authorization", "Bearer " + token))
            .andExpect(status().isOk());
}

@Test
public void testExpiredToken() {
    // Generate expired token (adjust expiration to 0 in test config)
    String token = jwtTokenProvider.generateToken("user1", "user@example.com", "ADMIN");
    
    mockMvc.perform(get("/v1/vendors")
            .header("Authorization", "Bearer " + token))
            .andExpect(status().isUnauthorized());
}
```

### Troubleshooting

| Issue | Solution |
|-------|----------|
| Token validation fails with signature error | Ensure jwt.secret is same across all instances |
| Token expires too quickly | Increase jwt.expiration value (in milliseconds) |
| Filter not intercepting requests | Verify path pattern in SecurityConfig registration |
| UserInfo is null in controller | Check if Authorization header is present and valid |
| "JWT secret must be at least 32 characters" | Update jwt.secret to minimum 32 characters |

### Dependencies

- **jjwt-api 0.12.3**: JWT parsing and creation
- **jjwt-impl 0.12.3**: JWT implementation
- **jjwt-jackson 0.12.3**: JSON processing for JWT

These are automatically included in pom.xml.

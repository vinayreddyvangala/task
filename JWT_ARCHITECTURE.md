# JWT Authentication Architecture

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT APPLICATION                           │
│                                                                     │
│  1. POST /v1/auth/login                                            │
│     {email: "user@example.com", password: "password"}              │
└────────────────────────────┬──────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     SPRING BOOT APPLICATION                         │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              AuthController                                 │   │
│  │  - /v1/auth/login                                          │   │
│  │  - /v1/auth/validate                                       │   │
│  │  - /v1/auth/refresh                                        │   │
│  └────────────────┬─────────────────────────────────────────┘   │
│                   │                                              │
│                   ▼                                              │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │            JwtTokenProvider                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐  │   │
│  │  │ - generateToken(userId, email, role)                 │  │   │
│  │  │ - validateToken(token)                               │  │   │
│  │  │ - getUserIdFromToken(token)                          │  │   │
│  │  │ - extractTokenFromHeader(header)                     │  │   │
│  │  └────────────────────────────────────────────────────────┘  │   │
│  └────────────────┬─────────────────────────────────────────┘   │
│                   │                                              │
│                   ▼                                              │
│  2. Return JWT Token                                             │
│     {token: "eyJ...", userId: "user", expiresIn: 3600000}       │
└────────────────────────────┬──────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT APPLICATION                           │
│                                                                     │
│  3. GET /v1/vendors                                                │
│     Header: Authorization: Bearer eyJ...                           │
└────────────────────────────┬──────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     SPRING BOOT APPLICATION                         │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │         JwtAuthenticationFilter (OncePerRequestFilter)      │   │
│  │                                                              │   │
│  │  1. Extract Authorization header                           │   │
│  │  2. Extract token using Bearer scheme                      │   │
│  │  3. Call validateToken()                                   │   │
│  │  4. Extract claims (userId, email, role)                  │   │
│  │  5. Create UserInfo object                                │   │
│  │  6. Attach to request attributes                          │   │
│  │  7. Continue filter chain                                 │   │
│  │                                                              │   │
│  │  ❌ On Error:                                               │   │
│  │  - Catch JwtTokenExpiredException → HTTP 401               │   │
│  │  - Catch JwtTokenInvalidException → HTTP 401               │   │
│  │  - Send JSON error response                                │   │
│  └────────────────┬─────────────────────────────────────────┘   │
│                   │                                              │
│                   ▼                                              │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │           CloudVendorController                             │   │
│  │  - @GetMapping ("/v1/vendors")                             │   │
│  │                                                              │   │
│  │  Can access:                                                │   │
│  │  - SecurityContextUtil.getCurrentUserId()                 │   │
│  │  - SecurityContextUtil.getCurrentUserInfo()               │   │
│  │  - request.getAttribute("userInfo")                        │   │
│  │                                                              │   │
│  │  Returns: CloudVendor data + 200 OK                        │   │
│  └────────────────┬─────────────────────────────────────────┘   │
│                   │                                              │
└───────────────────┼──────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT APPLICATION                           │
│                                                                     │
│  4. Response: [CloudVendor data]                                  │
└─────────────────────────────────────────────────────────────────────┘
```

## Request Flow Sequence

```
┌────────────┐       ┌─────────────────┐    ┌──────────────────┐
│  Client    │       │ JwtFilter       │    │ JwtTokenProvider │
├────────────┤       ├─────────────────┤    ├──────────────────┤
│            │       │                 │    │                  │
│ 1. Login   │       │                 │    │                  │
├────────────┤───────────────────────>│ 2. Generate Token  │
│ POST/login │       │ 3. Parse Auth   │    │                  │
│ {email,pwd}│       │    header       │    │                  │
│            │       │ 4. Extract      │────────────────────> │
│            │       │    token        │ 5. Validate Sig    │
│            │       │ 6. Extract User │<─────────────────── │
│            │       │    Info         │                      │
│            │       │ 7. Create       │                      │
│            │       │    UserInfo     │                      │
│            │       │ 8. Attach to    │                      │
│            │       │    request      │                      │
│            │       │                 │                      │
│<──────────────────── JWT Response ───┤                      │
│ Token      │       │                 │                      │
│            │       │                 │                      │
├────────────┤       └─────────────────┘    └──────────────────┘
│            │
│ 9. Store   │
│    Token   │
│            │
│ 10. Next   │
│     Request│
├────────────┤       ┌─────────────────┐    ┌──────────────────┐
│            │       │ JwtFilter       │    │ TokenProvider    │
│ GET /v1/.. │       │                 │    │                  │
│ Bearer:... │───────────────────────>│    │                  │
│            │ 11.   │ 12. Extract     │────────────────────> │
│            │ Intercept  header      │ 13. Validate       │
│            │       │ 14. Extract     │<─────────────────── │
│            │       │     token       │ 15. Claims OK      │
│            │       │ 16. Extract     │                      │
│            │       │     claims      │                      │
│            │       │ 17. Create      │                      │
│            │       │     UserInfo    │                      │
│            │       │ 18. Attach to   │                      │
│            │       │     request     │                      │
│            │       │ 19. Continue    │                      │
│            │       │     chain       │                      │
│            │       └────────┬────────┘    └──────────────────┘
│            │                │
│            │       ┌────────▼──────────┐
│            │       │ Controller         │
│            │       │                    │
│            │       │ - Access user info │
│            │       │ - Business logic   │
│            │       │ - Return response  │
│            │       └────────┬───────────┘
│            │                │
│<──────────────────── Response ──────────┤
│ Data       │                │            │
│            │                │            │
└────────────┘                └────────────┘
```

## Error Flow Sequence

```
┌────────────┐       ┌──────────────────────┐    ┌──────────────────┐
│  Client    │       │ JwtFilter            │    │ ExceptionHandler │
├────────────┤       ├──────────────────────┤    ├──────────────────┤
│            │       │                      │    │                  │
│ GET /v1/.. │       │                      │    │                  │
│ Bearer:BAD │───────────────────────────> │ 1. Extract token  │
│            │       │ 2. Intercept         │    │                  │
│            │       │ 3. Extract header    │    │                  │
│            │       │ 4. Extract token     │────────────────────> │
│            │       │ 5. Parse & Validate  │ 6. Check Signature│
│            │       │ 7. Token Invalid!    │<─ 7. Throw Exc.  │
│            │       │ 8. Catch Exception   │                      │
│            │       │ 9. Set HTTP 401      │                      │
│            │       │ 10. Create Response  │────────────────────> │
│            │       │ 11. Format error     │                      │
│            │       │     response         │<─────────────────── │
│            │       │ 12. Write response   │                      │
│            │       │                      │                      │
│<──────────────────── 401 Unauthorized ────┤                      │
│ {error,    │       │ {error, errorCode}   │                      │
│  errorCode}│       │                      │                      │
│            │       │                      │                      │
└────────────┘       └──────────────────────┘    └──────────────────┘
```

## Component Interaction Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                  Incoming HTTP Request                      │   │
│  └──────────────────────┬──────────────────────────────────────┘   │
│                         │                                           │
│                         ▼                                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              SecurityConfig                                 │   │
│  │  (Registers JwtAuthenticationFilter)                       │   │
│  └──────────────────────┬──────────────────────────────────────┘   │
│                         │                                           │
│                         ▼                                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              JwtAuthenticationFilter                        │   │
│  │  (Intercepts /v1/* requests)                              │   │
│  │                                                             │   │
│  │  ┌─────────────────────────────────────────────────────┐  │   │
│  │  │ doFilterInternal()                                  │  │   │
│  │  │  ├─ Read Authorization header                       │  │   │
│  │  │  ├─ Extract Bearer token                            │  │   │
│  │  │  ├─ Call JwtTokenProvider.validateToken()          │  │   │
│  │  │  ├─ Extract userId, email, role                    │  │   │
│  │  │  ├─ Create UserInfo object                         │  │   │
│  │  │  ├─ Set request attributes                         │  │   │
│  │  │  └─ Continue filter chain                          │  │   │
│  │  └─────────────────────────────────────────────────────┘  │   │
│  │                                                             │   │
│  │  ┌─────────────────────────────────────────────────────┐  │   │
│  │  │ shouldNotFilter()                                   │  │   │
│  │  │  ├─ Check if path starts with /v1/auth/           │  │   │
│  │  │  ├─ Check if path starts with /swagger-ui/        │  │   │
│  │  │  ├─ Check if path starts with /v3/api-docs/       │  │   │
│  │  │  └─ Return true to skip filter for public routes   │  │   │
│  │  └─────────────────────────────────────────────────────┘  │   │
│  └──────────────────────┬──────────────────────────────────────┘   │
│                         │                                           │
│                    ┌────┴─────┐                                    │
│                    │           │                                    │
│          Valid     ▼           ▼     Invalid/Expired               │
│        ┌─────────────────┐  ┌──────────────────────┐              │
│        │  Proceed to     │  │  Handle Exception    │              │
│        │  Controller     │  │                      │              │
│        │                 │  │  ├─ Set HTTP 401    │              │
│        └────────┬────────┘  │  ├─ Create error    │              │
│                 │           │  │   response       │              │
│                 ▼           │  └──┬────────────────┘              │
│        ┌──────────────────┐ │     │                               │
│        │ UserInfoAccess   │ │     ▼                               │
│        │ via:             │ │  RestExceptionHandler              │
│        │ - SecurityCtx    │ │  ├─ @ExceptionHandler             │
│        │ - getAttribute() │ │  ├─ Format error response         │
│        │                  │ │  └─ Return JSON error             │
│        └────────┬─────────┘ │                                     │
│                 │           └────────┬──────────────┬─────────┐  │
│                 ▼                    │              │         │   │
│        ┌──────────────────┐   HTTP 401       HTTP 401    HTTP 401 │
│        │ Controller/      │   with error response                  │
│        │ Service Logic    │   {error, errorCode, status}          │
│        │                  │                                        │
│        │ Uses:            │   JwtTokenExpiredException → 401      │
│        │ - userId         │   JwtTokenInvalidException → 401      │
│        │ - email          │   JwtException → 401                  │
│        │ - role           │                                        │
│        │                  │                                        │
│        └────────┬─────────┘                                        │
│                 │                                                  │
│                 ▼                                                  │
│        ┌──────────────────┐                                        │
│        │ Return Response  │                                        │
│        │ (200 OK + data)  │                                        │
│        └────────┬─────────┘                                        │
│                 │                                                  │
│                 ▼                                                  │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │            HTTP Response to Client                         │  │
│  │  ├─ 200 OK + JSON data (valid token)                      │  │
│  │  └─ 401 Unauthorized + error JSON (invalid token)         │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Data Model - JWT Token Structure

```
┌─────────────────────────────────────────────────────────────────────┐
│                    JWT TOKEN FORMAT                                 │
│                                                                     │
│  eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMSIsImVtYWlsIjoidXNl... │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ HEADER (Base64 encoded JSON)                                │  │
│  │ {                                                            │  │
│  │   "alg": "HS256",                                           │  │
│  │   "typ": "JWT"                                              │  │
│  │ }                                                            │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ PAYLOAD (Claims - Base64 encoded JSON)                      │  │
│  │ {                                                            │  │
│  │   "sub": "user1",              // Subject (userId)          │  │
│  │   "email": "user@example.com", // User email               │  │
│  │   "role": "ADMIN",             // User role                │  │
│  │   "iat": 1604000000,           // Issued at (timestamp)    │  │
│  │   "exp": 1604003600            // Expiration (timestamp)   │  │
│  │ }                                                            │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ SIGNATURE (HMAC-SHA256)                                     │  │
│  │ HMAC-SHA256(                                                │  │
│  │   base64(header) + "." + base64(payload),                  │  │
│  │   secret_key                                               │  │
│  │ )                                                            │  │
│  │                                                              │  │
│  │ Used to verify token hasn't been tampered with             │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Class Hierarchy

```
┌──────────────────────────────────────────────────────────────┐
│                    Throwable                                 │
│                       △                                      │
│                       │                                      │
│                Exception                                     │
│                       △                                      │
│                       │                                      │
│          ┌─────────────┴──────────────────┐                 │
│          │                                │                 │
│      RuntimeException              JwtException             │
│          △                              △                   │
│          │                              │                   │
│     (Java exceptions)    ┌──────────────┼──────────────┐   │
│                          │              │              │    │
│                JwtTokenExpiredException │     JwtException  │
│                JwtTokenInvalidException │                   │
│                JwtTokenMissingException │                   │
│                          │              │                   │
│                          └──────────────┘                   │
└──────────────────────────────────────────────────────────────┘
```

## Class Relationships

```
┌────────────────────────────────────────────────────────────┐
│ SecurityConfig                                             │
│ - Registers JwtAuthenticationFilter                       │
│ - Sets filter order and URL patterns                      │
└──────────────────┬──────────────────────────────────────┘
                   │ registers
                   ▼
┌────────────────────────────────────────────────────────────┐
│ JwtAuthenticationFilter extends OncePerRequestFilter      │
│ - Intercepts HTTP requests                                │
│ - Validates JWT tokens                                    │
│ - Attaches UserInfo to request                           │
└──────────────────┬──────────────────────────────────────┘
                   │ uses
                   ▼
┌────────────────────────────────────────────────────────────┐
│ JwtTokenProvider                                           │
│ - generateToken(userId, email, role)                     │
│ - validateToken(token)                                   │
│ - extractTokenFromHeader(header)                         │
│ - getUserIdFromToken(token)                              │
│ - getEmailFromToken(token)                               │
│ - getRoleFromToken(token)                                │
└──────────────────┬──────────────────────────────────────┘
                   │ creates
                   ▼
┌────────────────────────────────────────────────────────────┐
│ UserInfo                                                   │
│ - userId: String                                          │
│ - email: String                                           │
│ - role: UserRole                                          │
└────────────────────────────────────────────────────────────┘


┌────────────────────────────────────────────────────────────┐
│ AuthController                                             │
│ - POST /v1/auth/login                                    │
│ - GET /v1/auth/validate                                  │
│ - POST /v1/auth/refresh                                  │
└──────────────────┬──────────────────────────────────────┘
                   │ uses
                   ▼
┌────────────────────────────────────────────────────────────┐
│ JwtTokenProvider                                           │
│ (shared instance via dependency injection)                │
└────────────────────────────────────────────────────────────┘


┌────────────────────────────────────────────────────────────┐
│ RestExceptionHandler                                       │
│ @RestControllerAdvice                                    │
│ - @ExceptionHandler(JwtTokenExpiredException.class)      │
│ - @ExceptionHandler(JwtTokenInvalidException.class)      │
│ - @ExceptionHandler(JwtTokenMissingException.class)      │
│ - @ExceptionHandler(JwtException.class)                  │
└──────────────────┬──────────────────────────────────────┘
                   │ handles
                   ▼
┌────────────────────────────────────────────────────────────┐
│ JwtException (and subclasses)                             │
│ - thrown by JwtAuthenticationFilter                       │
│ - caught by RestExceptionHandler                          │
│ - formatted as JSON error response                        │
└────────────────────────────────────────────────────────────┘
```

---

This architecture ensures:
- ✅ Separation of concerns
- ✅ Reusable components
- ✅ Centralized exception handling
- ✅ Easy testing
- ✅ Extensible design

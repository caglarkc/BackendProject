# BackendProject

A modular Node.js and Express REST API backend featuring JWT authentication, token blacklisting, MongoDB persistence, Redis integration, request-scoped context tracking, and rate limiting.

## Key Features

- **Authentication & Token Management**: Registration, login, logout, password recovery, and access/refresh JWT flows (`jsonwebtoken`) using HTTP-only cookies and `Authorization: Bearer` headers, with automatic access-token refresh near expiration and MongoDB-backed token blacklisting (`BlacklistedToken`).
- **User & Address Management**: Profile retrieval/deletion, credential updates (email, phone, name, surname, password with `bcrypt` hashing), and multi-address CRUD with default address selection.
- **Admin & Audit Logging**: Role management, user lookup/deletion, system-wide address inspection, and operation log retrieval (`Log`).
- **Request Context & Error Handling**: `AsyncLocalStorage`-based `RequestContext` tracking request ID, IP, user metadata, and route details across async service calls, paired with typed error classes (`AppError`, `AuthError`, `DatabaseError`, `NotFoundError`, `RateLimitError`, `RedisError`, `ValidationError`).
- **Rate Limiting & Caching**: IP-, authentication-, and profile-scoped rate-limit models/services (`IpRateLimit`, `AuthRateLimit`, `ProfileRateLimit`), plus a `RedisService` wrapper for JSON/string key-value storage with TTL expiration.

## Tech Stack

- **Runtime & Web Framework**: Node.js, Express (`express`, `cors`, `cookie-parser`)
- **Database**: MongoDB with Mongoose (`mongoose`)
- **Cache / Store**: Redis (`redis`)
- **Auth & Security**: `jsonwebtoken`, `bcrypt`
- **Location Integration**: `geonames.js`, `axios`
- **Testing**: Jest (`jest`), SuperTest (`supertest`)

## Project Structure

```text
.
├── api/
│   ├── controllers/        # Route controllers (Auth, User, Admin, Address, Log, Location, Seller, Base)
│   └── routes/             # Express routers (authRoute, userRoute, adminRoute, logRoute)
├── config/                 # Database, Redis client, and centralized error message config
├── middleware/             # Auth, token blacklist, rate limiting, request context, and error handlers
│   └── errorHandler/
├── models/                 # Mongoose schemas (User, Admin, Seller, Address, Log, BlacklistedToken, RateLimits)
├── services/               # Business logic layer (Auth, User, Admin, Address, Log, Location, Token, Redis, RateLimit, Base)
├── tests/                  # Jest test setup and suites (auth, context, performance, integration)
├── utils/                  # Password hashing, JWT helpers, string/text utilities, constants, and custom errors
│   ├── constants/
│   └── errors/
├── jest.config.js
├── package.json
└── server.js               # Express app entry point and middleware/route registration
```

## Getting Started

### Prerequisites

- Node.js
- MongoDB instance
- Redis instance

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root with the variables used by the server and services:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/your-database
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
ACCESS_TOKEN_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_USERNAME=default
REDIS_PASSWORD=your_redis_password
GEONAMES_USERNAME=your_geonames_username
```

### Running the Server

```bash
# Development (with nodemon)
npm run dev

# Production
npm start
```

### Running Tests

```bash
# Run all Jest tests
npm test

# Run request context tests
npm run test:context

# Run tests with coverage
npm run test:coverage
```

## API Endpoints

Protected route groups (`/api/users`, `/api/admin`, `/api/logs`) require valid authentication via `tokenBlacklistMiddleware` and `authMiddleware`. Each router also exposes a `GET /` metadata endpoint describing its routes.

### Authentication (`/api/auth`)

- `POST /api/auth/register` — Register a new user
- `POST /api/auth/login` — Authenticate user and issue access/refresh cookies
- `POST /api/auth/logout` — Blacklist current token and clear auth cookies
- `POST /api/auth/forgotPassword` — Initiate password recovery
- `POST /api/auth/refresh` — Refresh the access token using the refresh cookie

### Users & Addresses (`/api/users`)

- `POST /api/users/getProfile` — Fetch authenticated user profile
- `POST /api/users/deleteProfile` — Delete user profile
- `POST /api/users/changePassword` — Update password
- `POST /api/users/changeEmail` — Update email address
- `POST /api/users/changePhone` — Update phone number
- `POST /api/users/changeName` — Update first name
- `POST /api/users/changeSurname` — Update last name
- `POST /api/users/addUserAddress` — Add a user address
- `POST /api/users/updateUserAddress` — Update an existing address
- `POST /api/users/setUserDefaultAddress` — Set default address
- `POST /api/users/getUserDefaultAddress` — Get default address
- `POST /api/users/getAllUserAddresses` — List all addresses for the user
- `POST /api/users/deleteUserAddress` — Delete a user address

### Admin (`/api/admin`)

- `POST /api/admin/getUser` — Get a user by ID
- `POST /api/admin/getAllUsers` — List all users
- `POST /api/admin/deleteUser` — Delete a user
- `POST /api/admin/changeRole` — Update a user's role
- `POST /api/admin/getAllAddresses` — List all addresses in the system
- `POST /api/admin/getAddressById` — Get address details by ID
- `POST /api/admin/deleteAddress` — Delete an address

### Logs (`/api/logs`)

- `POST /api/logs/all` — Retrieve operation logs

## License

ISC (as specified in `package.json`).

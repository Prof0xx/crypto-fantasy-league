# crypto-fantasy-league — API Design

> Complete API specification. Implement every endpoint exactly as described.
> Input/output types, business logic, error handling, and auth requirements are authoritative.

# API Design for Crypto Fantasy League

## Auth Endpoints

### POST /auth/register
- **Auth:** public
- **Description:** Registers a new user.
- **Input:**
```typescript
{
  username: string;  // unique username
  email: string;     // unique email, must be valid
}
```
- **Output (200):**
```typescript
{
  userId: number;
  username: string;
  email: string;
}
```
- **Business logic:**
  1. Validate input.
  2. Register user with Auth0.
  3. Insert user into `Users` table.
  4. Return user details.
- **Error responses:**
  - 400: Invalid input
  - 409: Username or email already exists
- **Rate limit:** 5 requests per minute

### POST /auth/login
- **Auth:** public
- **Description:** Logs in a user.
- **Input:**
```typescript
{
  email: string;     // user email
}
```
- **Output (200):**
```typescript
{
  token: string;     // Auth0 token
  userId: number;
}
```
- **Business logic:**
  1. Validate input.
  2. Authenticate user with Auth0.
  3. Return token and userId.
- **Error responses:**
  - 400: Invalid input
  - 401: Authentication failed
- **Rate limit:** 10 requests per minute

### POST /auth/logout
- **Auth:** user
- **Description:** Logs out a user.
- **Input:**
```typescript
{}
```
- **Output (200):**
```typescript
{
  message: string; // "Logged out successfully"
}
```
- **Business logic:**
  1. Invalidate user session with Auth0.
  2. Return success message.
- **Error responses:**
  - 401: Not authenticated
- **Rate limit:** 10 requests per minute

## User Endpoints

### GET /users/:id/profile
- **Auth:** user
- **Description:** Retrieves a user's profile.
- **Input:**
```typescript
{}
```
- **Output (200):**
```typescript
{
  userId: number;
  username: string;
  email: string;
  balance: number;
  createdAt: string;
}
```
- **Business logic:**
  1. Validate user authorization.
  2. Fetch user profile from `Users` table.
  3. Return user profile.
- **Error responses:**
  - 401: Not authenticated
  - 403: Unauthorized access
  - 404: User not found
- **Rate limit:** 10 requests per minute

### PATCH /users/:id/profile
- **Auth:** owner
- **Description:** Updates a user's profile.
- **Input:**
```typescript
{
  username?: string;  // optional, unique
  email?: string;     // optional, unique
}
```
- **Output (200):**
```typescript
{
  userId: number;
  username: string;
  email: string;
}
```
- **Business logic:**
  1. Validate input and user authorization.
  2. Update user details in `Users` table.
  3. Return updated profile.
- **Error responses:**
  - 400: Invalid input
  - 401: Not authenticated
  - 403: Unauthorized access
  - 409: Username or email already exists
- **Rate limit:** 5 requests per minute

## Portfolio Endpoints

### POST /portfolios
- **Auth:** user
- **Description:** Creates a new portfolio.
- **Input:**
```typescript
{
  name: string;  // portfolio name
  items: { cryptoId: number; allocation: number; }[];  // crypto allocations
}
```
- **Output (200):**
```typescript
{
  portfolioId: number;
}
```
- **Business logic:**
  1. Validate input.
  2. Ensure total allocation equals 100%.
  3. Insert portfolio into `Portfolios` table.
  4. Insert items into `PortfolioItems` table.
  5. Return portfolioId.
- **Error responses:**
  - 400: Invalid input or allocation not 100%
  - 401: Not authenticated
- **Rate limit:** 10 requests per hour

### GET /portfolios/:id
- **Auth:** owner
- **Description:** Retrieves a specific portfolio.
- **Input:**
```typescript
{}
```
- **Output (200):**
```typescript
{
  portfolio: {
    id: number;
    name: string;
    items: { cryptoId: number; allocation: number; }[];
  }
}
```
- **Business logic:**
  1. Validate user authorization.
  2. Fetch portfolio and items from `Portfolios` and `PortfolioItems`.
  3. Return portfolio details.
- **Error responses:**
  - 401: Not authenticated
  - 403: Unauthorized access
  - 404: Portfolio not found
- **Rate limit:** 10 requests per minute

## Scoring Endpoints

### POST /portfolios/:id/score
- **Auth:** admin
- **Description:** Calculates the score for a portfolio.
- **Input:**
```typescript
{}
```
- **Output (200):**
```typescript
{
  score: number;
}
```
- **Business logic:**
  1. Fetch portfolio items.
  2. Retrieve current market data.
  3. Calculate score using the scoring formula.
  4. Insert score into `Scores` table.
  5. Return score.
- **Error responses:**
  - 401: Not authenticated
  - 403: Unauthorized access
  - 404: Portfolio not found
- **Rate limit:** 100 requests per day

## Transaction Endpoints

### GET /users/:id/transactions
- **Auth:** owner
- **Description:** Retrieves a user's transaction history.
- **Input:**
```typescript
{
  page?: number;  // pagination, default 1
  limit?: number; // pagination, default 10, max 50
}
```
- **Output (200):**
```typescript
{
  transactions: {
    id: number;
    type: string;
    amount: number;
    balanceBefore: number;
    balanceAfter: number;
    createdAt: string;
  }[];
  pagination: {
    page: number;
    limit: number;
    total: number;
  }
}
```
- **Business logic:**
  1. Validate user authorization.
  2. Fetch transactions from `Transactions` table with pagination.
  3. Return transactions and pagination info.
- **Error responses:**
  - 401: Not authenticated
  - 403: Unauthorized access
- **Rate limit:** 10 requests per minute

## Community Endpoints

### GET /community/posts
- **Auth:** user
- **Description:** Retrieves community posts.
- **Input:**
```typescript
{
  page?: number;  // pagination, default 1
  limit?: number; // pagination, default 10, max 50
}
```
- **Output (200):**
```typescript
{
  posts: {
    id: number;
    userId: number;
    content: string;
    createdAt: string;
  }[];
  pagination: {
    page: number;
    limit: number;
    total: number;
  }
}
```
- **Business logic:**
  1. Fetch community posts with pagination.
  2. Return posts and pagination info.
- **Error responses:**
  - 401: Not authenticated
- **Rate limit:** 10 requests per minute

## Health Check Endpoint

### GET /health
- **Auth:** public
- **Description:** Checks the health of the service.
- **Input:**
```typescript
{}
```
- **Output (200):**
```typescript
{
  status: string; // "ok"
  uptime: number; // in seconds
  dbConnection: boolean; // true if connected
}
```
- **Business logic:**
  1. Check service uptime.
  2. Verify database connection.
  3. Return health status.
- **Error responses:**
  - 503: Service unavailable
- **Rate limit:** 100 requests per minute

## Webhook Endpoints

### POST /webhooks/crypto-updates
- **Auth:** public
- **Description:** Receives updates from the crypto data provider.
- **Input:**
```typescript
{
  updates: {
    cryptoId: number;
    price: number;
  }[];
}
```
- **Output (200):**
```typescript
{
  message: string; // "Updates processed"
}
```
- **Business logic:**
  1. Validate input.
  2. Update prices in the database.
  3. Trigger score recalculation if necessary.
  4. Return success message.
- **Error responses:**
  - 400: Invalid input
- **Rate limit:** 1000 requests per day

This API design covers the main functionalities required for the Crypto Fantasy League, ensuring a comprehensive and scalable solution for user engagement and interaction with cryptocurrency markets.

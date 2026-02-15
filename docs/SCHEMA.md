# crypto-fantasy-league — Data Model

> Complete database schema. Implement this exactly as written using the ORM from DECISIONS.md.
> Do not modify field names, types, or relations without running `council refine`.

```prisma
// User model to store user information and authentication details
model User {
  id             String    @id @default(cuid())
  email          String    @unique
  name           String?
  avatar         String?
  role           UserRole  @default(USER)
  passwordHash   String
  emailVerified  Boolean   @default(false)
  balance        Decimal   @default(0.0000) @db.Decimal(19, 4)
  createdAt      DateTime  @default(now())
  updatedAt      DateTime  @updatedAt
  deletedAt      DateTime?
  portfolios     Portfolio[]
  sessions       Session[]
  transactions   Transaction[]
  notifications  Notification[]
  auditLogs      AuditLog[]
}

// Enum for user roles
enum UserRole {
  USER  // Regular user
  ADMIN // Administrator with elevated privileges
}

// Session model for user sessions, used by authentication systems
model Session {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  token     String   @unique
  expiresAt DateTime
  createdAt DateTime @default(now())

  @@index([userId])
}

// Cryptocurrency model to store supported cryptocurrencies
model Cryptocurrency {
  id        String   @id @default(cuid())
  symbol    String   @unique
  name      String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

// Portfolio model to represent user-created portfolios of cryptocurrencies
model Portfolio {
  id        String          @id @default(cuid())
  userId    String
  user      User            @relation(fields: [userId], references: [id], onDelete: Cascade)
  name      String
  items     PortfolioItem[]
  scores    Score[]
  createdAt DateTime        @default(now())
  updatedAt DateTime        @updatedAt
  deletedAt DateTime?

  @@index([userId])
}

// PortfolioItem model to represent individual cryptocurrency allocations within a portfolio
model PortfolioItem {
  id          String          @id @default(cuid())
  portfolioId String
  portfolio   Portfolio       @relation(fields: [portfolioId], references: [id], onDelete: Cascade)
  cryptoId    String
  cryptocurrency Cryptocurrency @relation(fields: [cryptoId], references: [id])
  allocation  Decimal          @db.Decimal(5, 2) // Allocation percentage
  createdAt   DateTime         @default(now())
  updatedAt   DateTime         @updatedAt

  @@index([portfolioId])
  @@index([cryptoId])
}

// Score model to store calculated scores for portfolios
model Score {
  id          String     @id @default(cuid())
  portfolioId String
  portfolio   Portfolio  @relation(fields: [portfolioId], references: [id], onDelete: Cascade)
  score       Decimal    @db.Decimal(19, 4)
  calculatedAt DateTime
  createdAt   DateTime   @default(now())

  @@index([portfolioId])
}

// Transaction model for logging all financial transactions
model Transaction {
  id            String   @id @default(cuid())
  userId        String
  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  type          TransactionType
  amount        Decimal  @db.Decimal(19, 4)
  balanceBefore Decimal  @db.Decimal(19, 4)
  balanceAfter  Decimal  @db.Decimal(19, 4)
  referenceId   String?
  referenceType String?
  createdAt     DateTime @default(now())

  @@index([userId])
}

// Enum for transaction types
enum TransactionType {
  DEPOSIT     // User deposits funds
  WITHDRAWAL  // User withdraws funds
  REWARD      // Reward given to user
}

// Notification model to store user notifications
model Notification {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  type      NotificationType
  title     String
  body      String
  read      Boolean  @default(false)
  readAt    DateTime?
  metadata  Json
  createdAt DateTime @default(now())

  @@index([userId])
}

// Enum for notification types
enum NotificationType {
  PORTFOLIO_UPDATE // Notification about portfolio changes
  SCORE_UPDATE     // Notification about score changes
  SYSTEM_ALERT     // System-wide alerts
}

// AuditLog model to track user actions for auditing purposes
model AuditLog {
  id         String   @id @default(cuid())
  userId     String
  user       User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  action     String
  entityType String
  entityId   String
  metadata   Json
  createdAt  DateTime @default(now())

  @@index([userId])
}
```

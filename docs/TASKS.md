# crypto-fantasy-league — Task Queue

> Each task is a unit of work for one Cursor agent session.
> Work top-to-bottom. Do not skip. Do not reorder.
> Mark `[x]` when verify passes. Add a completion note.
>
> **Done definition:** A task is only complete when its Verify commands pass AND this file is updated with `[x]` and a 1-2 line note. No exceptions.

## Task List for Crypto Fantasy League

## - [ ] T1 Project scaffold & local dev environment

**Scope:** Initialize the project using Next.js as specified in the product definition. Install all dependencies listed in docs/DECISIONS.md, including NestJS, PostgreSQL, Redis, CoinGecko API, Auth0, Socket.io, and Tailwind CSS. Set up linting, formatting, and TypeScript configuration. Create docker-compose.yml for local PostgreSQL and Redis. Copy .env.example to .env.local.

**Files:**
- `package.json` — all dependencies from DECISIONS.md
- `docker-compose.yml` — PostgreSQL + Redis
- `tsconfig.json` — TypeScript config
- `.eslintrc.js` — linting rules
- `.prettierrc` — formatting rules
- `src/` — initial folder structure

**AC:**
- All dependencies from DECISIONS.md installed without errors
- `npm run lint` passes
- `npx tsc --noEmit` passes
- Docker services start with `docker compose up -d`
- Folder structure matches the layout

**Verify:**
```bash
npm install
npm run lint
npx tsc --noEmit
docker compose up -d && sleep 3 && docker compose ps | grep -q "running" && docker compose down
```

## - [ ] T2 Database schema

**Scope:** Implement the complete schema from docs/SCHEMA.md using TypeORM. Create initial migration scripts for the database tables: Users, Sessions, Cryptocurrencies, Portfolios, PortfolioItems, Scores, Transactions, Notifications, and AuditLogs.

**Files:**
- `src/database/migrations/` — migration scripts
- `src/entities/` — TypeORM entity files

**AC:**
- All tables from docs/SCHEMA.md are created
- Initial migration runs without errors

**Verify:**
```bash
npx typeorm migration:run && npx typeorm schema:sync
```

## - [ ] T3 Seed data

**Scope:** Create realistic development seed data that exercises every model and relation in the database. Include users, portfolios, cryptocurrencies, and scores.

**Files:**
- `src/database/seeds/` — seed scripts

**AC:**
- Seed data populates the database without errors
- All models and relations are exercised

**Verify:**
```bash
npx typeorm seed:run
```

## - [ ] T4 Authentication setup

**Scope:** Set up authentication using Auth0 as specified in docs/DECISIONS.md. Implement login, signup, and session management.

**Files:**
- `src/auth/` — Auth0 integration code
- `src/routes/auth.ts` — API routes for authentication

**AC:**
- Users can log in and sign up using Auth0
- Sessions are managed securely

**Verify:**
```bash
npx ts-node scripts/test-auth.ts
```

**Files:**
- `scripts/test-auth.ts` — Tests login and signup functionality

## - [ ] T5 Authorization middleware

**Scope:** Implement authorization middleware to protect routes based on the user's role (user, admin) as specified in docs/BUSINESS_RULES.md.

**Files:**
- `src/middleware/authorization.ts` — authorization logic

**AC:**
- Routes are protected based on user roles
- Unauthorized access is prevented

**Verify:**
```bash
npx ts-node scripts/test-authorization.ts
```

**Files:**
- `scripts/test-authorization.ts` — Tests protected routes

## - [ ] T6 Portfolio API

**Scope:** Implement the Portfolio API endpoints from docs/API.md, including Create Portfolio, Get Portfolio, and related business rules from docs/BUSINESS_RULES.md.

**Files:**
- `src/routes/portfolio.ts` — API routes for portfolio management

**AC:**
- Endpoints function as specified
- Business rules are enforced

**Verify:**
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/portfolio | grep -q "200"
```

## - [ ] T7 Scoring API

**Scope:** Implement the Scoring API endpoint from docs/API.md, including Calculate Score and related business rules from docs/BUSINESS_RULES.md.

**Files:**
- `src/routes/scoring.ts` — API routes for scoring

**AC:**
- Scoring calculations are accurate
- Business rules are enforced

**Verify:**
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/scoring | grep -q "200"
```

## - [ ] T8 Leaderboard API

**Scope:** Implement the Leaderboard API endpoint from docs/API.md, including Get Leaderboard and related business rules from docs/BUSINESS_RULES.md.

**Files:**
- `src/routes/leaderboard.ts` — API routes for leaderboard

**AC:**
- Leaderboard displays correct rankings
- Business rules are enforced

**Verify:**
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/leaderboard | grep -q "200"
```

## - [ ] T9 Notifications API

**Scope:** Implement the Notifications API endpoint from docs/API.md, including Get Notifications for users.

**Files:**
- `src/routes/notifications.ts` — API routes for notifications

**AC:**
- Users receive correct notifications
- Notifications are marked as read

**Verify:**
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/notifications | grep -q "200"
```

## - [ ] T10 Transactions API

**Scope:** Implement the Transactions API endpoint from docs/API.md, including Transaction History for users.

**Files:**
- `src/routes/transactions.ts` — API routes for transactions

**AC:**
- Users can view transaction history
- Transactions are recorded accurately

**Verify:**
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/transactions | grep -q "200"
```

## - [ ] T11 Real-time Market Data Integration

**Scope:** Integrate real-time market data using CoinGecko API and Socket.io for updates.

**Files:**
- `src/services/marketData.ts` — CoinGecko API integration
- `src/websocket/marketUpdates.ts` — Socket.io setup for real-time updates

**AC:**
- Market data is updated in real-time
- Users receive updates without delay

**Verify:**
```bash
npx ts-node scripts/test-market-data.ts
```

**Files:**
- `scripts/test-market-data.ts` — Tests real-time market data updates

## - [ ] T12 Community Features API

**Scope:** Implement community features including forums and chat rooms using Socket.io for real-time interaction.

**Files:**
- `src/routes/community.ts` — API routes for community features
- `src/websocket/communityChat.ts` — Socket.io setup for chat

**AC:**
- Users can post and interact in real-time
- Community guidelines are enforced

**Verify:**
```bash
npx ts-node scripts/test-community.ts
```

**Files:**
- `scripts/test-community.ts` — Tests community features

## - [ ] T13 Design system setup

**Scope:** Configure the design system from docs/DESIGN.md, implementing color palette, typography, spacing, and setting up the component library using Tailwind CSS and shadcn/ui.

**Files:**
- `tailwind.config.js` — Tailwind CSS configuration
- `src/styles/` — global styles and theme setup

**AC:**
- Design system matches specs
- Components are styled consistently

**Verify:**
```bash
npm run build
```

## - [ ] T14 Shared layout components

**Scope:** Create shared layout components including app shell, navigation, sidebar, and footer per docs/DESIGN.md screen specs.

**Files:**
- `src/components/Layout/` — layout components

**AC:**
- Layout components match design specs
- Responsive behavior is implemented

**Verify:**
```bash
npm run build
```

## - [ ] T15 Landing Page

**Scope:** Build the landing page per the / route screen spec in docs/DESIGN.md, including hero section, feature highlights, and CTA.

**Files:**
- `src/pages/index.tsx` — landing page component

**AC:**
- Page matches design specs
- Responsive and interactive elements work

**Verify:**
```bash
npm run build
```

## - [ ] T16 Signup/Login Pages

**Scope:** Build the signup and login pages per the /signup and /login screen specs in docs/DESIGN.md, including form validation and social login options.

**Files:**
- `src/pages/signup.tsx` — signup page component
- `src/pages/login.tsx` — login page component

**AC:**
- Pages match design specs
- Form validation works correctly

**Verify:**
```bash
npm run build
```

## - [ ] T17 Dashboard Page

**Scope:** Build the dashboard page per the /dashboard screen spec in docs/DESIGN.md, including portfolio overview and market data.

**Files:**
- `src/pages/dashboard.tsx` — dashboard page component

**AC:**
- Page matches design specs
- Data is fetched and displayed correctly

**Verify:**
```bash
npm run build
```

## - [ ] T18 Portfolio Pages

**Scope:** Build the portfolio creation and detail pages per the /portfolio/new and /portfolio/[id] screen specs in docs/DESIGN.md.

**Files:**
- `src/pages/portfolio/new.tsx` — portfolio creation page component
- `src/pages/portfolio/[id].tsx` — portfolio detail page component

**AC:**
- Pages match design specs
- Data is fetched and displayed correctly

**Verify:**
```bash
npm run build
```

## - [ ] T19 Leaderboard Page

**Scope:** Build the leaderboard page per the /leaderboard screen spec in docs/DESIGN.md, displaying user rankings.

**Files:**
- `src/pages/leaderboard.tsx` — leaderboard page component

**AC:**
- Page matches design specs
- Data is fetched and displayed correctly

**Verify:**
```bash
npm run build
```

## - [ ] T20 Profile Page

**Scope:** Build the user profile page per the /profile screen spec in docs/DESIGN.md, including account settings.

**Files:**
- `src/pages/profile.tsx` — profile page component

**AC:**
- Page matches design specs
- Data is fetched and displayed correctly

**Verify:**
```bash
npm run build
```

## - [ ] T21 Admin Dashboard

**Scope:** Build the admin dashboard per the /admin screen spec in docs/DESIGN.md, including user management tools.

**Files:**
- `src/pages/admin.tsx` — admin dashboard component

**AC:**
- Page matches design specs
- Admin tools function correctly

**Verify:**
```bash
npm run build
```

## - [ ] T22 Educational Content Page

**Scope:** Build the educational content page per the /educational screen spec in docs/DESIGN.md, displaying articles and tutorials.

**Files:**
- `src/pages/educational.tsx` — educational content page component

**AC:**
- Page matches design specs
- Content is displayed correctly

**Verify:**
```bash
npm run build
```

## - [ ] T23 Real-time Features

**Scope:** Implement real-time features using WebSocket for portfolio updates and community interactions.

**Files:**
- `src/websocket/realTimeFeatures.ts` — WebSocket setup

**AC:**
- Real-time updates function correctly
- Users receive updates without delay

**Verify:**
```bash
npx ts-node scripts/test-real-time.ts
```

**Files:**
- `scripts/test-real-time.ts` — Tests real-time features

## - [ ] T24 Payment Integration

**Scope:** Integrate payment processing for premium subscriptions using Stripe.

**Files:**
- `src/services/payment.ts` — Stripe integration

**AC:**
- Users can subscribe to premium features
- Payments are processed securely

**Verify:**
```bash
npx ts-node scripts/test-payment.ts
```

**Files:**
- `scripts/test-payment.ts` — Tests payment processing

## - [ ] T25 Background Jobs

**Scope:** Implement background jobs for score calculation and notification dispatch using BullMQ.

**Files:**
- `src/jobs/scoreCalculation.ts` — score calculation job
- `src/jobs/notificationDispatch.ts` — notification dispatch job

**AC:**
- Jobs run on schedule without errors
- Notifications are dispatched correctly

**Verify:**
```bash
npx ts-node scripts/test-jobs.ts
```

**Files:**
- `scripts/test-jobs.ts` — Tests background jobs

## - [ ] T26 Unit Tests

**Scope:** Write unit tests for critical business logic, referencing specific rules from BUSINESS_RULES.md.

**Files:**
- `src/tests/unit/` — unit test files

**AC:**
- All critical logic is covered
- Tests pass without errors

**Verify:**
```bash
npm test
```

## - [ ] T27 API Integration Tests

**Scope:** Write API integration tests for each endpoint group.

**Files:**
- `src/tests/integration/` — integration test files

**AC:**
- All endpoints are covered
- Tests pass without errors

**Verify:**
```bash
npm test
```

## - [ ] T28 E2E Tests

**Scope:** Write E2E tests with Playwright for core user flows from DESIGN.md.

**Files:**
- `src/tests/e2e/` — E2E test files

**AC:**
- All core flows are covered
- Tests pass without errors

**Verify:**
```bash
npx playwright test
```

## - [ ] T29 CI/CD Pipeline

**Scope:** Set up CI/CD pipeline using GitHub Actions, including environment configuration.

**Files:**
- `.github/workflows/ci-cd.yml` — CI/CD pipeline configuration

**AC:**
- Pipeline runs on push to main
- Linting, testing, and deployment steps function correctly

**Verify:**
```bash
cat .github/workflows/ci-cd.yml && echo "Workflow files exist"
```

## - [ ] T30 Production Deployment

**Scope:** Set up production deployment and monitoring on AWS.

**Files:**
- `deploy/` — deployment scripts and configuration

**AC:**
- Application deploys to production without errors
- Monitoring tools are set up

**Verify:**
```bash
npm run build
```

## - [ ] T31 Smoke Test

**Scope:** Run the full app, execute core user flows, and verify everything works end-to-end.

**Files:**
- `scripts/smoke-test.ts` — smoke test script

**AC:**
- Core user flows function correctly
- No critical errors occur

**Verify:**
```bash
npm run build && npm test
```

**Files:**
- `scripts/smoke-test.ts` — Executes core user flows and verifies end-to-end functionality

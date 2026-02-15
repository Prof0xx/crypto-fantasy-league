# crypto-fantasy-league — Runbook

> Every command you need to develop, test, and deploy this app.
> If a command isn't here, don't guess — add it.

## Prerequisites
```bash
# Node.js version 16 or higher
# Docker
# AWS CLI configured with necessary permissions
```

## Install
```bash
npm install
```

## Local services (Database, Redis, etc.)
```bash
docker compose up -d
# Wait for services: docker compose ps
```

## Environment setup
```bash
cp .env.example .env.local
# Then fill in the required values — see .env.example for descriptions
```

## Database
```bash
npm run typeorm migration:run
npm run seed
# No specific DB GUI command provided
```

## Dev
```bash
npm run dev
```

## Lint
```bash
npm run lint
```

## Typecheck
```bash
npm run typecheck
```

## Test
```bash
npm run test:unit
npm run test:integration
npm run test:e2e
```

## Build
```bash
npm run build
```

## Deploy
```bash
eb deploy
```

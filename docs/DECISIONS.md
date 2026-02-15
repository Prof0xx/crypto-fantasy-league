# crypto-fantasy-league — Technology Decisions

> Locked choices from the council. Do not change without running `council refine`.
> **OSS-first policy:** If a package is listed in "OSS Accelerators" below, use it. Do not build a custom version.

## Section 1: Technology Stack

| Decision               | Choice                   | Why                                                                 |
|------------------------|--------------------------|---------------------------------------------------------------------|
| Backend Framework      | Node.js with NestJS      | Provides a robust framework for scalable and maintainable server-side applications. |
| Database               | PostgreSQL               | Supports complex queries and transactions, essential for financial data handling. |
| Real-time Data         | Redis with WebSockets    | Low latency and enables real-time updates to the frontend.          |
| Cryptocurrency Data    | CoinGecko API            | Provides comprehensive and reliable cryptocurrency market data.     |
| Authentication         | Auth0                    | Offers secure and scalable authentication with minimal setup.       |
| Deployment             | AWS (Elastic Beanstalk, RDS, ElastiCache) | Provides a comprehensive suite of services for scalable deployment. |
| Frontend Framework     | Next.js                  | Offers SSR and SSG, essential for SEO and performance.              |
| Styling                | Tailwind CSS             | Allows for rapid design iteration and consistency.                  |
| Component Library      | shadcn/ui                | Offers a modern and flexible component library.                     |
| State Management       | React Query and Zustand  | Efficient server state management and lightweight client-side state management. |
| Real-time Communication| Socket.io                | Provides robust real-time communication.                            |

## Section 2: OSS Accelerators (Don't Build What Exists)

| Category             | Package         | What It Gives Us                                 | Install Command               |
|----------------------|-----------------|--------------------------------------------------|-------------------------------|
| Full-stack Framework | Next.js         | Provides a robust framework for building the web app | `npm install next`            |
| Backend Framework    | NestJS          | Provides a robust framework for building scalable and maintainable server-side applications | `npm install @nestjs/core`    |
| ORM                  | TypeORM         | Provides a powerful ORM for database management   | `npm install typeorm`         |
| Real-time Communication | Socket.io    | Provides robust real-time communication           | `npm install socket.io`       |
| Job Queue            | BullMQ          | Supports Redis-based job queues                   | `npm install bullmq`          |
| UI Component Library | shadcn/ui       | Provides a comprehensive set of customizable components | `npm install shadcn/ui`       |
| Wallet Connectors    | Web3Modal       | Simplifies wallet connections                     | `npm install web3modal`       |
| Chart Libraries      | Recharts        | Easy-to-use charting library for React            | `npm install recharts`        |

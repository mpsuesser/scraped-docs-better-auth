---
url: https://better-auth.com/llms.txt/docs/adapters/prisma
title: "Prisma"
description: ""
access_date: 2026-12-11T03:35:15.370Z
current_date: 2026-12-11T03:35:15.370Z
---

Integrate Better Auth with Prisma.

Prisma ORM is an open-source database toolkit that simplifies database access and management in applications by providing a type-safe query builder and an intuitive data modeling interface.

For an introduction to Prisma ORM, see [Prisma getting started](https://www.prisma.io/docs/v7/getting-started).

## Installation

To use the Prisma adapter, install `@better-auth/prisma-adapter`:

#### npm

```
npm install @better-auth/prisma-adapter
```

#### pnpm

#### yarn

#### bun

The example below uses Prisma 7 and PostgreSQL. If Prisma is not already configured, follow [Prisma's PostgreSQL quickstart for Prisma 7](https://www.prisma.io/docs/v7/prisma-orm/quickstart/postgresql) before continuing.

## Setup

The examples below use the following project structure:

.env

prisma7.config.ts

schema.prisma

client.ts

prisma.ts

auth.ts

### Configure Prisma

If you are starting a new Prisma project, install the Prisma 7 CLI, Prisma Client, and the PostgreSQL driver adapter:

#### npm

```
npm install -D prisma@7
```

#### pnpm

#### yarn

#### bun

#### npm

Install Prisma Client and the PostgreSQL adapter

```
npm install @prisma/client@7 @prisma/adapter-pg@7
```

#### pnpm

#### yarn

#### bun

Then initialize Prisma with PostgreSQL and an explicit Prisma Client output path:

#### npm

```
npx prisma init --datasource-provider postgresql --output ../src/generated/prisma
```

#### pnpm

#### yarn

#### bun

This creates `prisma/schema.prisma`, `prisma7.config.ts`, and `.env`. Prisma versions before 7.10 name the config file `prisma.config.ts`. Set `DATABASE_URL` in `.env` to your PostgreSQL connection string.

If Prisma is already configured in your project, keep your existing datasource and output path and skip this initialization command.

Generate Prisma Client after configuring its output path:

#### npm

```
npx prisma generate
```

#### pnpm

#### yarn

#### bun

### Create the Prisma client

Import `PrismaClient` from the output path configured in your Prisma schema and pass the PostgreSQL driver adapter to it:

```
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "../generated/prisma/client";

const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is not set");
}

const adapter = new PrismaPg({
  connectionString: databaseUrl,
});

export const prisma = new PrismaClient({ adapter });
```

Create one `PrismaClient` instance and reuse it across your application. Frameworks with hot reloading or serverless runtimes may require a framework-specific lifecycle pattern.

### Configure Better Auth

Pass the Prisma Client instance to the Better Auth Prisma adapter:

```
import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { prisma } from "./prisma";

export const auth = betterAuth({
  database: prismaAdapter(prisma, {
    provider: "postgresql",
  }),
});
```

## Schema generation & migration

The [Better Auth CLI](https://better-auth.com/docs/concepts/cli) generates the Prisma schema required by your Better Auth configuration and plugins. Use the Prisma CLI to create and apply a migration from the generated schema.

| Prisma Schema Generation | Prisma Schema Migration |
| --- | --- |
| ✅ Supported | ❌ Not Supported |

#### npm

```
npx auth@latest generate
```

#### pnpm

#### yarn

#### bun

The Better Auth CLI updates your Prisma schema but does not apply the migration. Use Prisma to create the database migration, then regenerate Prisma Client:

```
npx prisma migrate dev --name add-better-auth
npx prisma generate
```

On SQL Server, a bare `String` field holds at most 1,000 characters, which OAuth tokens can exceed. If your `Account` model has bare `accessToken`, `refreshToken`, or `idToken` fields, add `@db.NVarChar(Max)` to them, then create and apply a migration.

On MySQL, a bare `String` field holds at most 191 characters, which list and JSON fields such as OAuth redirect URIs can exceed. Add `@db.Text` to those fields that are not unique or indexed, remove any `@default(...)` on them, then create and apply a migration.

## Joins

Database joins are useful when Better-Auth needs to fetch related data from multiple tables in a single query. Endpoints like `/get-session`, `/get-full-organization` and many others benefit greatly from this feature, seeing upwards of 2x to 3x performance improvements depending on database latency.

The Prisma adapter supports joins out of the box since version `1.4.0`. To enable this feature, set `advanced.database.joins` to `true` in your auth configuration.

```
import { betterAuth } from "better-auth";

export const auth = betterAuth({
  advanced: {
    database: {
      joins: true,
    },
  },
});
```

## Additional Information

- If you're looking for performance improvements or tips, take a look at our guide to [performance optimizations](https://better-auth.com/docs/guides/optimizing-for-performance).
- [How to use Prisma ORM with Better Auth and Next.js](https://www.prisma.io/docs/guides/authentication/better-auth/nextjs)
- [How to use Prisma ORM with Better Auth and Astro](https://www.prisma.io/docs/guides/authentication/better-auth/astro)

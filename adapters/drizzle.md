---
url: https://better-auth.com/llms.txt/docs/adapters/drizzle
title: "Drizzle"
description: ""
access_date: 2026-12-26T12:17:31.157Z
current_date: 2026-12-26T12:17:31.157Z
---

Integrate Better Auth with Drizzle ORM.

Drizzle ORM is a powerful and flexible ORM for Node.js and TypeScript. It provides a simple and intuitive API for working with databases, and supports a wide range of databases including MySQL, PostgreSQL, SQLite, and more.

Before getting started, make sure you have Drizzle installed and configured. For more information, see [Drizzle Documentation](https://orm.drizzle.team/docs/overview/)

## Installation

To use the Drizzle adapter, you need to install the `@better-auth/drizzle-adapter` package:

#### npm

```
npm install @better-auth/drizzle-adapter
```

#### pnpm

#### yarn

#### bun

## Example Usage

You can use the Drizzle adapter to connect to your database as follows.

```
import { betterAuth } from "better-auth";
import { drizzleAdapter } from "@better-auth/drizzle-adapter";
import { db } from "./database.ts";

export const auth = betterAuth({
  database: drizzleAdapter(db, { 
    provider: "sqlite", // or "pg" or "mysql"
  }), 
  //... the rest of your config
});
```

## Schema generation & migration

The [Better Auth CLI](https://better-auth.com/docs/concepts/cli) allows you to generate or migrate your database schema based on your Better Auth configuration and plugins.

To generate the schema required by Better Auth, run the following command:

#### npm

```
npx auth@latest generate
```

#### pnpm

#### yarn

#### bun

To generate and apply the migration, run the following commands:

#### generate

#### npm

#### migrate

```
npx drizzle-kit generate # generate the migration file
```

#### pnpm

#### yarn

#### bun

## Joins

Database joins are useful when Better-Auth needs to fetch related data from multiple tables in a single query. Endpoints like `/get-session`, `/get-full-organization` and many others benefit greatly from this feature, seeing upwards of 2x to 3x performance improvements depending on database latency.

The Drizzle adapter supports joins out of the box since version `1.4.0`. To enable this feature, set `advanced.database.joins` to `true` in your auth configuration.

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

When a table has multiple foreign keys to the same table, each relation pair must use a matching [`relationName`](https://orm.drizzle.team/docs/relations#disambiguating-relations). The CLI generates these names automatically. If you generated your schema with an older CLI, regenerate it or add matching names to both sides.

The `relationName` prefix follows your table naming: with `usePlural: true` it is plural (`tests_userId`), otherwise singular (`test_userId`). Keep both sides identical.

```
export const usersRelations = relations(users, ({ many }) => ({
  testsByUserId: many(tests, { relationName: "tests_userId" }),
  testsByManagerId: many(tests, { relationName: "tests_managerId" }),
}));

export const testsRelations = relations(tests, ({ one }) => ({
  user: one(users, {
    fields: [tests.userId],
    references: [users.id],
    relationName: "tests_userId",
  }),
  manager: one(users, {
    fields: [tests.managerId],
    references: [users.id],
    relationName: "tests_managerId",
  }),
}));
```

Do not keep both singular and plural aliases for the same foreign key (for example, both `user` and `users`). Drizzle treats those as separate relations and cannot infer which reverse relation a join should use.

## Transactions

[Transactions](https://better-auth.com/docs/concepts/database#transactions) are off by default. Check that your database and driver support interactive transactions, then set `transaction` to `true`:

```
export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "pg",
    transaction: true, 
  }),
});
```

Cloudflare D1 doesn't support interactive transactions, so leave this off there.

## Modifying Table Names

The Drizzle adapter expects the schema you define to match the table names. For example, if your Drizzle schema maps the `user` table to `users`, you need to manually pass the schema and map it to the user table.

```
import { betterAuth } from "better-auth";
import { db } from "./drizzle";
import { drizzleAdapter } from "@better-auth/drizzle-adapter";
import { schema } from "./schema";

export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "sqlite", // or "pg" or "mysql"
    schema: { 
      ...schema, 
      user: schema.users, 
    }, 
  }),
});
```

You can either modify the provided schema values like the example above, or you can mutate the auth config's `modelName` property directly. For example:

```
import { betterAuth } from "better-auth";

export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "sqlite", // or "pg" or "mysql"
    schema,
  }),
  user: {
    modelName: "users", 
  }
});
```

## Modifying Field Names

We map field names based on property you passed to your Drizzle schema. For example, if you want to modify the `email` field to `email_address`, you simply need to change the Drizzle schema to:

```
export const user = mysqlTable("user", {
  // Changed field name without changing the schema property name
  // This allows drizzle & better-auth to still use the original field name,
  // while your DB uses the modified field name
  email: varchar("email_address", { length: 255 }).notNull().unique(), 
  // ... others
});
```

You can either modify the Drizzle schema like the example above, or you can mutate the auth config's `fields` property directly. For example:

```
import { betterAuth } from "better-auth";

export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "sqlite", // or "pg" or "mysql"
    schema,
  }),
  user: {
    fields: {
      email: "email_address", 
    }
  }
});
```

## Date Columns

The schema the CLI generates stores dates with Drizzle's date mode, such as `timestamp()` on PostgreSQL and MySQL, and `integer({ mode: "timestamp_ms" })` on SQLite. Date columns that hold strings also work: `timestamp({ mode: "string" })`, MySQL `datetime({ mode: "string" })`, and SQLite `text()`.

For a string column, Better Auth writes the date in UTC: ISO 8601 (`2026-01-16T16:50:54.888Z`), or `2026-01-16 16:50:54.888` on MySQL. It reads a value without a time zone as UTC. On PostgreSQL, `timestamp({ mode: "string", withTimezone: true })` stores an absolute instant, and the values it returns carry an offset, so reading them does not depend on that rule.

## String filters

`contains`, `starts_with`, and `ends_with` match a substring, prefix, or suffix of the field. The value is matched as written, including `_`, `%`, and `\`.

## Using Plural Table Names

If all your tables are using plural form, you can just pass the `usePlural` option:

```
import { betterAuth } from "better-auth";

export const auth = betterAuth({
  database: drizzleAdapter(db, {
    ...
    usePlural: true, 
  }),
});
```

## Custom Schema namespace

If you're using PostgreSQL and you want to generate the schema with a custom schema namespace, you can pass the `schemaName` option to the Drizzle adapter.

```
export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "pg",
    schemaName: "auth", 
  }),
});
```

Then when using the Better Auth CLI, it will generate the schema that looks something like this:

```
npx auth@latest generate
```

```
export const authSchema = pgSchema("auth");

export const user = authSchema.table("user", {...});
export const session = authSchema.table("session", {...});
```

The `schemaName` option is also supported by the `@better-auth/drizzle-adapter/relations-v2` adapter described below.

## Drizzle Relations v2

The default Drizzle adapter uses Relations v1. For Drizzle Relations v2, use `@better-auth/drizzle-adapter/relations-v2`.

Install the adapter:

#### npm

```
npm install @better-auth/drizzle-adapter
```

#### pnpm

#### yarn

#### bun

Configure Better Auth with the v2 adapter and your auth schema:

```
import { betterAuth } from 'better-auth';
import { drizzleAdapter } from '@better-auth/drizzle-adapter/relations-v2'; 
import { db } from './db.ts';
import * as schema from './auth-schema.ts';

export const auth = betterAuth({
    database: drizzleAdapter(db, {
        provider: 'sqlite', // or "pg" or "mysql"
        schema, 
    }),
    //... the rest of your config
});
```

Then regenerate your schema using the Better Auth CLI:

#### npm

```
npx auth@latest generate
```

#### pnpm

#### yarn

#### bun

Merge the generated auth relations after your app's relations in your existing Drizzle configuration:

```
import { authRelations } from './auth-schema.ts';
import { relations } from './app-schema.ts';

export const db = drizzle({
    client,
    relations: { ...relations, ...authRelations }, 
});
```

## Additional Information

- If you're looking for performance improvements or tips, take a look at our guide to [performance optimizations](https://better-auth.com/docs/guides/optimizing-for-performance).

# Supabase Migration Documentation

This document outlines the process, commands, and queries required to move the backend database infrastructure to Supabase.

## Overview

The application currently uses Prisma (with SQLite in development) and Supabase (for Auth and Storage). The goal is to fully migrate the relational database to Supabase (PostgreSQL).

## Prerequisites

1.  **Supabase Project**: Create a new project on [Supabase](https://supabase.com).
2.  **Environment Variables**: Update your `.env` file with Supabase credentials.

```env
# Database Connection String (Transaction Pooler recommended for Serverless/Prisma)
DATABASE_URL="postgresql://postgres:[PASSWORD]@db.[PROJECT_REF].supabase.co:5432/postgres?pgbouncer=true"

# Direct Connection String (Session Pooler) for migrations
DIRECT_URL="postgresql://postgres:[PASSWORD]@db.[PROJECT_REF].supabase.co:5432/postgres"

# Supabase API Credentials
SUPABASE_URL="https://[PROJECT_REF].supabase.co"
SUPABASE_SERVICE_ROLE_KEY="[YOUR_SERVICE_ROLE_KEY]"
SUPABASE_ANON_KEY="[YOUR_ANON_KEY]"
```

## Migration Strategy

There are two main approaches to setting up the database schema on Supabase: using Prisma or using raw SQL migrations.

### Option A: Prisma Migration (Recommended for DX)

1.  **Update Prisma Schema**:
    Modify `prisma/schema.prisma` to use PostgreSQL provider.

    ```prisma
    datasource db {
      provider = "postgresql"
      url      = env("DATABASE_URL")
      directUrl = env("DIRECT_URL")
    }
    ```

2.  **Run Migration**:
    Run the following command to apply the schema to your Supabase instance.
    ```bash
    npx prisma migrate dev --name init_supabase
    ```
    *This command will create all tables defined in your `schema.prisma` file.*

3.  **Generate Client**:
    ```bash
    npx prisma generate
    ```

### Option B: SQL Migration (Native Supabase)

If you prefer to manage the schema directly in Supabase or use the provided SQL dumps.

1.  **Locate Schema File**:
    The complete schema definition is located at `supabase/migration/Beauty_Services_Marketplace_Schema.sql`.

2.  **Execute SQL**:
    - Go to the **SQL Editor** in your Supabase Dashboard.
    - Open the `Beauty_Services_Marketplace_Schema.sql` file.
    - Copy and paste the content into the SQL Editor.
    - Click **Run**.

    *This file contains all table definitions, indexes, RLS policies, and triggers.*

## Data Migration & Seeding

Since the current development uses SQLite, you may need to seed the new database.

1.  **Seed Data**:
    There are scripts available to seed initial data. However, ensure `src/scripts/seed-dashboard-data.ts` exists and is compatible with PostgreSQL.

    If you used Option A (Prisma), you can use the Prisma seeding feature if configured in `package.json`.

    Otherwise, you can insert initial data using SQL or a custom script.
    The `Beauty_Services_Marketplace_Schema.sql` file already includes some initial inserts for:
    - Service Categories
    - Admin User (`admin@homebonzenga.com` / `admin123`)

## Codebase Updates

To fully utilize Supabase, ensure the application code points to the correct database.

1.  **Prisma Client**: Ensure `src/lib/prisma.ts` (if exists) or where `new PrismaClient()` is called uses the new configuration.
2.  **Supabase Client**: `src/lib/supabase.ts` is already configured to use `SUPABASE_URL` and keys. This client is used for Auth, Storage, and sometimes direct DB access (bypassing Prisma).
3.  **Authentication**: The SQL migration sets up triggers (`handle_new_user`) to sync Supabase Auth users with the public `users` table. Ensure your frontend registration flow uses Supabase Auth or the `/auth/register` endpoints that handle this sync.

## Verification

After migration, verify the connection:

1.  Run the application: `npm run dev`
2.  Check the logs for `✅ Supabase connection test successful`.
3.  Try to login with the admin credentials provided in the SQL seed.

## Important Notes on RLS (Row Level Security)

The SQL migration file (`Beauty_Services_Marketplace_Schema.sql`) enables RLS on all tables and adds policies.
- **Prisma**: When using Prisma with the `postgres` role (connection string), it typically bypasses RLS.
- **Supabase Client**: When using `supabase-js` client on the backend with `service_role_key`, it bypasses RLS.
- **Frontend/Anon**: Requests from the frontend (using `anon_key`) **WILL** be subject to RLS policies. Ensure these policies matches your application logic.

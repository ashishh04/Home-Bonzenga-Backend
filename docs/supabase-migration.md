# Supabase Migration & Setup Guide

This guide outlines the process for moving the database schema to Supabase and configuring the application to work with it. The application logic is already written to use the Supabase JS client, so the primary task is setting up the environment and schema.

## 1. Prerequisites

- A [Supabase](https://supabase.com/) account and project.
- Node.js installed.
- Supabase CLI (optional but recommended for local dev).

## 2. Environment Configuration

Create a `.env` file in the root of the project with the following variables. You can find these in your Supabase project settings (Project Settings -> API).

```env
# Supabase URL (e.g., https://xyz.supabase.co)
SUPABASE_URL=your_supabase_project_url

# Supabase Anon Key (public)
SUPABASE_ANON_KEY=your_supabase_anon_key

# Supabase Service Role Key (secret - do not expose to client)
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Database connection string for Prisma (Transaction mode, port 6543)
# Format: postgres://postgres.[project-ref]:[password]@aws-0-[region].pooler.supabase.com:6543/postgres?pgbouncer=true
DATABASE_URL=your_supabase_connection_string

# JWT Settings (should match Supabase Auth settings if using built-in Auth)
JWT_SECRET=your_jwt_secret
```

## 3. Database Migration Process

The project uses Prisma for schema management. To migrate the schema to Supabase:

1.  **Update `prisma/schema.prisma`**:
    Change the provider from `sqlite` to `postgresql`.

    ```prisma
    datasource db {
      provider = "postgresql"
      url      = env("DATABASE_URL")
    }
    ```

2.  **Push Schema to Supabase**:
    Run the following command to create the tables in your Supabase Postgres database.

    ```bash
    npx prisma db push
    ```

    *Note: This command will create all tables defined in `prisma/schema.prisma`. It is safe to run on a new database. For existing production databases, use `prisma migrate dev` workflows.*

3.  **Seed Data (Optional)**:
    If you have seed scripts (e.g., `prisma/seed.ts`), run them to populate initial data.

    ```bash
    npx prisma db seed
    ```

## 4. Special Considerations

### Access Logs Table
The authentication logic (`src/routes/auth.ts`) attempts to write to a table named `access_log`.
However, the Prisma schema defines this model as `AccessLog` which maps to `access_logs` (plural).

To ensure the code works correctly, you should verify the table name in Supabase after migration. If the code expects `access_log` (singular) but the table is `access_logs` (plural), you may need to either:
-   Rename the table in Supabase: `ALTER TABLE access_logs RENAME TO access_log;`
-   Or create a view/alias.

*Note: The code wraps the insertion in a try-catch block, so it will not crash if the table is missing, but logging will be skipped.*

### Row Level Security (RLS)
Supabase enables RLS by default on new tables.
-   The backend uses `SUPABASE_SERVICE_ROLE_KEY` in `src/lib/supabase.ts`, which bypasses RLS. This is correct for backend API routes.
-   If you plan to access Supabase directly from the frontend, you must define RLS policies in the Supabase Dashboard SQL Editor.

### Triggers and Functions
If your application relies on database triggers (e.g., for `updatedAt` timestamps), Prisma handles this for the `@updatedAt` attribute. However, if you have custom SQL logic, ensure those are applied via a migration script.

## 5. Verification

After migration, you can verify the setup by running the health check endpoint:

```bash
# Start the server
npm start

# Check health
curl http://localhost:3001/api/health
```

You can also check the `vendor` table in Supabase Dashboard to see if the auto-generated test vendors (if any) are present.

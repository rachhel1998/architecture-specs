# Express + TypeScript Backend Architecture

A generic, reusable architecture reference for building Express 5 + TypeScript + Drizzle ORM + Better Auth + Zod APIs. Use this document as a blueprint when scaffolding new projects or instructing AI coding agents.

---

## 1. Core Tech Stack

- **Runtime & Language:** Node.js (ESM `"type": "module"`), TypeScript (`ES2022`, `moduleResolution: "bundler"`, `@/*` path alias to `./src/*`)
- **Framework:** Express 5 (native async error forwarding — no `asyncHandler` wrapper required)
- **Database & ORM:** PostgreSQL (`pg`) *(recommended)* + Drizzle ORM & Drizzle Kit
- **Authentication:** Better Auth (`better-auth/node` + `drizzleAdapter`)
- **Validation:** Zod (request payloads, query/route params, and environment variables)
- **Security:** `helmet`, `cors` (with `credentials: true`)
- **Build & Dev:** `tsx watch` for development, `tsc && tsc-alias --resolve-full-paths` for production builds

---

## 2. Preferred Folder Structure

```text
project-root/
├── src/
│   ├── config/                   # Environment & third-party/auth configuration
│   │   ├── env.ts                # Zod-validated environment variables
│   │   └── auth.ts               # Better Auth instance & plugins
│   ├── controllers/              # HTTP layer grouped by access scope
│   │   ├── public/               # Unauthenticated / webhook endpoints
│   │   │   └── <feature>.controller.ts
│   │   ├── user/                 # Authenticated user endpoints
│   │   │   └── <feature>.controller.ts
│   │   └── admin/                # Admin-only endpoints
│   │       └── <feature>.controller.ts
│   ├── database/                 # Drizzle ORM setup, schemas & migrations
│   │   ├── app.schema.ts         # Application domain tables
│   │   ├── auth.schema.ts        # Authentication tables
│   │   ├── drizzle.ts            # PostgreSQL pool, Drizzle instance & health check
│   │   └── migrations/           # Generated SQL migrations
│   ├── middleware/               # Express middleware
│   │   ├── auth.middleware.ts    # requireAuth, requireRole, requireAdmin
│   │   ├── error.middleware.ts   # notFoundHandler, errorHandler
│   │   └── validate.middleware.ts# Optional route-level Zod middleware
│   ├── routes/                   # Scope-based Express routers
│   │   ├── public.route.ts
│   │   ├── user.route.ts
│   │   └── admin.route.ts
│   ├── services/                 # Business logic & database operations
│   │   └── <domain>.service.ts
│   ├── utils/                    # Shared helpers, errors, types & formatters
│   │   ├── constants.ts
│   │   ├── errors.util.ts        # AppError hierarchy
│   │   ├── pagination.util.ts    # Pagination schema & response builder
│   │   ├── response.util.ts      # apiResponse(res) helper
│   │   ├── service.util.ts       # validateBody / validateQuery / validateParams
│   │   └── types.util.ts         # Express Request module augmentation
│   └── server.ts                 # App entry point, middleware, routes & shutdown
├── uploads/                      # Local file uploads (served statically)
├── drizzle.config.ts             # Drizzle Kit configuration
├── package.json
└── tsconfig.json
```

---

## 3. Architectural Principles & Layer Responsibilities

1. **Strict Layering (`Routes -> Controllers -> Services -> Database`)**
   - **Routes (`src/routes/<scope>.route.ts`):** Group endpoints by access level (`public`, `user`, `admin`), not by individual resource files. Mount scope-wide auth middleware in `server.ts`.
   - **Controllers (`src/controllers/<scope>/<feature>.controller.ts`):** Exported as plain object literals. Co-locate Zod validation schemas and inferred types at the top of the file. Controllers only extract request data, validate inputs, call a service method, and send a standardized response via `apiResponse(res)`.
   - **Services (`src/services/<domain>.service.ts`):** Exported as plain object literals. Hold all business rules, Drizzle queries, and transactions. Never access `req` or `res`. Throw domain `AppError` subclasses directly on failure.
   - **Database (`src/database/`):** Split auth tables (`auth.schema.ts`) from domain tables (`app.schema.ts`). Export a combined `schema` and `db` instance from `drizzle.ts`.

2. **Exception-Driven Error Handling**
   - Never manually return error JSON (`res.status(400).json(...)`) inside controllers or services.
   - Throw `AppError` subclasses (`BusinessRule`, `RecordNotFound`, `ValidationError`, `UnauthorizedError`, `ForbiddenError`, `InvalidRequest`). Express 5 forwards thrown/rejected errors to `errorHandler` automatically.

3. **Naming Conventions**
   - Files: `<name>.controller.ts`, `<name>.service.ts`, `<scope>.route.ts`, `<name>.middleware.ts`, `<name>.util.ts`, `<name>.schema.ts`.
   - Exports: camelCase object literals matching scope + feature (e.g., `userOrdersController`, `adminOrdersController`, `orderService`, `userRouter`).
   - Imports: Always use the `@/` path alias (e.g., `import { db } from "@/database/drizzle";`).

---

## 4. Key Code Snippets

### 4.1 Environment Validation (`src/config/env.ts`)

Fail fast at startup if required environment variables are missing or invalid.

```ts
import dotenv from "dotenv";
import { z } from "zod";

dotenv.config({ path: ".env.local" });
dotenv.config();

const envSchema = z.object({
  PORT: z.coerce.number().default(5000),
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
  CORS_ORIGIN: z.string().default("http://localhost:5173"),

  DB_HOST: z.string().min(1, "DB_HOST is required"),
  DB_PORT: z.coerce.number().default(5432),
  DB_USER: z.string().min(1, "DB_USER is required"),
  DB_PASS: z.string(),
  DB_NAME: z.string().min(1, "DB_NAME is required"),

  BETTER_AUTH_SECRET: z.string().min(16),
  BETTER_AUTH_URL: z.string().default("http://localhost:5000"),
});

const parsed = envSchema.safeParse(process.env);
if (!parsed.success) {
  console.error("Invalid environment variables:", JSON.stringify(parsed.error.format(), null, 2));
  throw new Error("Missing or invalid environment variables");
}

export const env = parsed.data;
```

### 4.2 Database Pool & Drizzle Setup (`src/database/drizzle.ts`)

Cache the connection pool globally in development to prevent pool exhaustion during hot reloads, and enforce UTC.

```ts
import { Pool } from "pg";
import { drizzle } from "drizzle-orm/node-postgres";
import * as appSchema from "@/database/app.schema";
import * as authSchema from "@/database/auth.schema";
import { env } from "@/config/env";

export const schema = { ...appSchema, ...authSchema };

declare global {
  var drizzlePoolCache: Pool | undefined;
}

export const pool =
  global.drizzlePoolCache ??
  new Pool({
    host: env.DB_HOST,
    port: env.DB_PORT,
    user: env.DB_USER,
    password: env.DB_PASS,
    database: env.DB_NAME,
    max: 10,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000,
  });

if (!global.drizzlePoolCache) {
  pool.on("connect", (client) => {
    client.query("SET TIME ZONE 'UTC'");
  });
}

if (process.env.NODE_ENV !== "production") {
  global.drizzlePoolCache = pool;
}

export const db = drizzle(pool, { schema });

export async function testDbConnection(): Promise<boolean> {
  try {
    await pool.query("SELECT 1");
    return true;
  } catch {
    return false;
  }
}
```

### 4.3 Domain Errors (`src/utils/errors.util.ts`)

All operational errors extend `AppError` for consistent JSON serialization.

```ts
export type ErrorDetails = Record<string, string>;

export abstract class AppError extends Error {
  abstract readonly code: string;
  abstract readonly statusCode: number;
  readonly details?: ErrorDetails;

  constructor(message: string, details?: ErrorDetails) {
    super(message);
    this.name = this.constructor.name;
    this.details = details;
    Error.captureStackTrace(this, this.constructor);
  }

  toJSON() {
    return {
      code: this.code,
      message: this.message,
      ...(this.details && Object.keys(this.details).length > 0 ? { details: this.details } : {}),
    };
  }
}

export class BusinessRule extends AppError {
  readonly code = "BUSINESS_RULE";
  readonly statusCode = 400;
}

export class ValidationError extends AppError {
  readonly code = "VALIDATION_ERROR";
  readonly statusCode = 400;
}

export class InvalidRequest extends AppError {
  readonly code = "INVALID_REQUEST";
  readonly statusCode = 400;
}

export class UnauthorizedError extends AppError {
  readonly code = "UNAUTHORIZED";
  readonly statusCode = 401;
}

export class ForbiddenError extends AppError {
  readonly code = "FORBIDDEN";
  readonly statusCode = 403;
}

export class RecordNotFound extends AppError {
  readonly code = "RECORD_NOT_FOUND";
  readonly statusCode = 404;
}

export class UnknownError extends AppError {
  readonly code = "UNKNOWN_ERROR";
  readonly statusCode = 500;
}
```

### 4.4 Standardized Response & Pagination (`src/utils/response.util.ts` & `src/utils/pagination.util.ts`)

```ts
// src/utils/response.util.ts
import type { Response } from "express";

export function apiResponse(res: Response) {
  return {
    ok: <T>(data: T): Response => res.status(200).json(data),
    okMessage: (message: string): Response => res.status(200).json({ message }),
    created: <T>(data: T): Response => res.status(201).json(data),
    createdMessage: (message: string): Response => res.status(201).json({ message }),
    noContent: (): Response => res.status(204).send(),
  };
}
```

```ts
// src/utils/pagination.util.ts
import { z } from "zod";

export const paginationQuerySchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  limit: z.coerce.number().int().positive().max(100).default(20),
});

export interface PaginationOptions {
  page?: number;
  limit?: number;
}

export function createPaginatedResponse<T, S = Record<string, unknown>>(
  items: T[],
  total: number,
  page: number,
  limit: number,
  summary?: S
) {
  const safePage = Math.max(1, Number(page) || 1);
  const safeLimit = Math.max(1, Number(limit) || 20);

  return {
    items,
    summary: (summary ?? {}) as S,
    pagination: {
      page: safePage,
      pages: Math.ceil(total / safeLimit) || 1,
      limit: safeLimit,
      total,
    },
  };
}
```

### 4.5 In-Controller Validation Helpers (`src/utils/service.util.ts`)

```ts
import type { ZodType, ZodIssue } from "zod";
import { ValidationError } from "@/utils/errors.util";

export function formatZodIssues(issues: ZodIssue[]): Record<string, string> {
  const details: Record<string, string> = {};
  for (const issue of issues) {
    details[issue.path.join(".") || "value"] = issue.message;
  }
  return details;
}

export function validateBody<T>(schema: ZodType<T>, body: unknown): T {
  const result = schema.safeParse(body);
  if (!result.success) {
    throw new ValidationError("Request body validation failed", formatZodIssues(result.error.issues));
  }
  return result.data;
}

export function validateQuery<T>(schema: ZodType<T>, query: unknown): T {
  const result = schema.safeParse(query);
  if (!result.success) {
    throw new ValidationError("Query parameters validation failed", formatZodIssues(result.error.issues));
  }
  return result.data;
}

export function validateParams<T>(schema: ZodType<T>, params: unknown): T {
  const result = schema.safeParse(params);
  if (!result.success) {
    throw new ValidationError("Route parameters validation failed", formatZodIssues(result.error.issues));
  }
  return result.data;
}
```

### 4.6 Controller & Service Pattern

```ts
// src/controllers/user/orders.controller.ts
import type { Request, Response } from "express";
import { z } from "zod";
import { orderService } from "@/services/order.service";
import { apiResponse } from "@/utils/response.util";
import { validateBody, validateQuery } from "@/utils/service.util";
import { paginationQuerySchema } from "@/utils/pagination.util";

export const createOrderSchema = z.object({
  itemId: z.string().min(1),
  quantity: z.coerce.number().int().positive(),
});

export const listOrdersQuerySchema = paginationQuerySchema.extend({
  status: z.enum(["pending", "completed", "cancelled"]).optional(),
});

export const userOrdersController = {
  async list(req: Request, res: Response): Promise<void> {
    const userId = req.user!.id;
    const query = validateQuery(listOrdersQuerySchema, req.query);
    const result = await orderService.getUserOrders(userId, query);
    apiResponse(res).ok(result);
  },

  async create(req: Request, res: Response): Promise<void> {
    const userId = req.user!.id;
    const data = validateBody(createOrderSchema, req.body);
    const order = await orderService.createOrder(userId, data.itemId, data.quantity);
    apiResponse(res).created(order);
  },
};
```

```ts
// src/services/order.service.ts
import crypto from "crypto";
import { eq, desc, and, count } from "drizzle-orm";
import { db } from "@/database/drizzle";
import { orders } from "@/database/app.schema";
import { createPaginatedResponse, type PaginationOptions } from "@/utils/pagination.util";
import { BusinessRule } from "@/utils/errors.util";

export const orderService = {
  async getUserOrders(
    userId: string,
    options: PaginationOptions & { status?: "pending" | "completed" | "cancelled" }
  ) {
    const page = Math.max(1, Number(options.page) || 1);
    const limit = Math.min(100, Math.max(1, Number(options.limit) || 20));
    const offset = (page - 1) * limit;

    const conditions = [eq(orders.userId, userId)];
    if (options.status) conditions.push(eq(orders.status, options.status));
    const whereClause = and(...conditions);

    const [totalRecord] = await db.select({ total: count() }).from(orders).where(whereClause);
    const items = await db
      .select()
      .from(orders)
      .where(whereClause)
      .orderBy(desc(orders.createdAt))
      .limit(limit)
      .offset(offset);

    return createPaginatedResponse(items, totalRecord?.total ?? 0, page, limit);
  },

  async createOrder(userId: string, itemId: string, quantity: number) {
    if (quantity <= 0) {
      throw new BusinessRule("Quantity must be greater than zero");
    }

    const id = crypto.randomUUID();
    const [created] = await db
      .insert(orders)
      .values({ id, userId, itemId, quantity, status: "pending" })
      .returning();

    return created;
  },
};
```

### 4.7 Middleware & Server Wiring (`src/server.ts`)

Mount Better Auth **before** `express.json()`, mount scope routers with auth middleware, and register `notFoundHandler` + `errorHandler` last.

```ts
// src/server.ts
import express, { type Application } from "express";
import path from "path";
import helmet from "helmet";
import cors from "cors";
import { toNodeHandler } from "better-auth/node";
import { env } from "@/config/env";
import { auth } from "@/config/auth";
import { publicRouter } from "@/routes/public.route";
import { userRouter } from "@/routes/user.route";
import { adminRouter } from "@/routes/admin.route";
import { requireAuth, requireAdmin } from "@/middleware/auth.middleware";
import { errorHandler, notFoundHandler } from "@/middleware/error.middleware";
import { pool, testDbConnection } from "@/database/drizzle";

const app: Application = express();

app.use(helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } }));
app.use(
  cors({
    origin: env.CORS_ORIGIN,
    credentials: true,
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allowedHeaders: ["Content-Type", "Authorization", "X-Requested-With"],
  })
);

// Mount Better Auth before body parsers
app.all(["/api/auth", "/api/auth/*splat"], toNodeHandler(auth));

app.use(express.json({ limit: "10mb" }));
app.use(express.urlencoded({ extended: true, limit: "10mb" }));
app.use("/uploads", express.static(path.resolve(process.cwd(), "uploads")));

app.get("/api/health", async (_req, res) => {
  const dbConnected = await testDbConnection();
  res.status(200).json({ status: "ok", database: dbConnected ? "connected" : "disconnected" });
});

app.use("/api/public", publicRouter);
app.use("/api/user", requireAuth, userRouter);
app.use("/api/admin", requireAuth, requireAdmin, adminRouter);

app.use(notFoundHandler);
app.use(errorHandler);

export const server = app.listen(env.PORT, async () => {
  await testDbConnection();
});

async function gracefulShutdown(signal: string) {
  server.close(async () => {
    await pool.end();
    process.exit(0);
  });
}

process.on("SIGINT", () => gracefulShutdown("SIGINT"));
process.on("SIGTERM", () => gracefulShutdown("SIGTERM"));

export default app;
```

# Next.js Project Architecture

A reusable Next.js (App Router) + TypeScript architecture and folder structure guide. Use this as the standard blueprint when scaffolding new Next.js projects (full-stack with built-in API + Drizzle ORM, or frontend-only with an optional external backend) or instructing AI agents where to place files and how to structure modules.

---

## 1. Preferred Tech Stack & Libraries

Always use these libraries unless explicitly told otherwise:

- **Framework & Routing**: `next` (v16+ App Router, Turbopack), `react`, `typescript` (`strict: true`)
- **Server State & HTTP**: `@tanstack/react-query` + `axios` (never use raw `fetch` or `useEffect` for client-side API calls)
- **Forms & Validation**: `react-hook-form`, `@hookform/resolvers`, `zod`
- **Styling & UI**: `tailwindcss` (v4), `tw-animate-css`, `tailwind-merge` + `clsx` (`lib/utils.ts`), `class-variance-authority`, `lucide-react` (icons), `motion` (animations), `sonner` (toasts)
- **UI Primitives**: `shadcn` *(recommended)* for `components/ui/`
- **Authentication & RBAC**: `better-auth` (`admin` + `emailOTP` plugins) *(when using built-in backend or JS/TS backend)*
- **Database & ORM** *(optional — built-in backend only)*: `drizzle-orm`, `pg` *(PostgreSQL recommended)*, `drizzle-kit`
- **Email** *(optional — built-in backend only)*: `nodemailer` (`lib/smtp.ts`) for transactional OTP and notification emails

---

## 2. Core Principles

- **Route-Group & Portal Driven**: Separate public, auth, and authenticated portal routes using Next.js Route Groups (`app/(marketing)/`, `app/(auth)/`, `app/(dashboard)/`).
- **Direct Concrete Imports**: Always import directly from the target file using the `@/*` path alias (e.g., `@/queries/courses.queries`). Do **not** use `index.ts` barrel files inside `components/`, `queries/`, or `schemas/` (only `types/index.ts` acts as a shared types entry).
- **Optional Built-in Backend**: Keep `database/`, `app/api/`, `lib/auth.ts`, `lib/api-response.ts`, and `lib/smtp.ts` only when Next.js serves as the backend. When using an external backend, omit those and point `lib/api.ts` at `API_BASE_URL`.
- **Paired Data Layer**: Every API domain is split into a typed `<domain>.api.ts` file (Axios calls via `@/lib/api`) and a TanStack Query `<domain>.queries.ts` file (key factories, `queryOptions`, `mutationOptions`, and hooks).
- **Shared Validation Contracts**: Define Zod schemas once in `schemas/<domain>.schema.ts` and reuse them in both React Hook Form (`zodResolver`) and API Route Handlers (`safeParse`, when using the built-in backend).
- **Strict Separation of Concerns**: Keep database schemas/pooling in `database/` (if built-in backend), auth/HTTP/SMTP singletons in `lib/`, server state in `queries/`, validation in `schemas/`, domain interfaces in `types/`, and UI in `components/`.
- **Server-First with Streaming Shells**: Keep layouts/pages Server Components by default, wrap dynamic navigation/sidebar shells in `<Suspense>`, and use Client Components (`"use client"`) only where interactivity, forms, or browser APIs are required.

---

## 3. Preferred Folder Structure

```text
.
├── next.config.js                  # Next.js config (cacheComponents, partialPrefetching, Turbopack)
├── proxy.ts                        # Next.js 16 request proxy (redirects, session & role gating)
├── drizzle.config.ts               # [Built-in backend] Drizzle Kit config (PostgreSQL dialect, migrations output)
├── eslint.config.mjs               # ESLint flat config (next/core-web-vitals + typescript)
├── package.json
├── tsconfig.json                   # Strict TS config with "@/*": ["./*"]
├── server.js                       # Optional custom Node.js HTTP server for production
├── public/
│   ├── assets/                     # Static bundled images, logos, icons
│   └── storage/                    # Local uploaded files organized by domain subfolder
│
├── app/
│   ├── layout.tsx                  # Root layout (next/font, ThemeProvider, QueryProvider, AppToaster)
│   ├── globals.css                 # Tailwind v4 @import, @theme inline tokens, dark variant
│   ├── (marketing)/                # Public pages & marketing layout
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── (auth)/                     # Authentication pages (/login, /reset-password)
│   │   └── layout.tsx
│   ├── (dashboard)/                # Protected multi-role portals
│   │   ├── layout.tsx              # Shared platform shell (Sidebar + MobileHeader in Suspense)
│   │   ├── console/                # Admin / operator portal (/console/*)
│   │   └── <portal>/               # Standard user / member portal (e.g. /student/*, /portal/*)
│   └── api/                        # [Built-in backend] RESTful Next.js Route Handlers (omit if external backend)
│       ├── auth/[...all]/route.ts  # Better Auth catch-all handler
│       ├── upload/route.ts         # Authenticated file upload endpoint
│       └── <domain>/               # Domain CRUD endpoints (route.ts + [id]/route.ts)
│
├── components/
│   ├── ui/                         # Generic, domain-agnostic UI primitives (kebab-case)
│   ├── animations/                 # Reusable motion animation variants
│   ├── providers/                  # Client providers (ThemeProvider, QueryProvider, AppToaster)
│   ├── common/                     # Cross-portal shared UI (navbars, sidebars, footers, logo, theme toggle)
│   ├── marketing/                  # Public-facing widgets and page sections/
│   └── platform/                   # Authenticated portal dialogs, editors, and feature views
│
├── constants/
│   └── site.ts                     # Static site metadata, navigation links, contact info
│
├── database/                       # [Built-in backend] Drizzle + PostgreSQL (omit if external backend)
│   ├── drizzle.ts                  # Singleton pg.Pool & Drizzle instance
│   ├── auth-schema.ts              # Better Auth managed tables
│   ├── app-schema.ts               # Application tables, pgEnum definitions, indexes, timestamps()
│   └── migrations/                 # Drizzle Kit generated SQL migrations
│
├── lib/
│   ├── api.ts                      # Axios instance, response interceptor, ApiError & getApiErrorMessage()
│   ├── api-response.ts             # [Built-in backend] Standardized NextResponse builder ({ code, message, details? })
│   ├── auth.ts                     # [Built-in backend] Server Better Auth configuration
│   ├── authClient.ts               # Client Better Auth instance with plugins
│   ├── authRoles.ts                # Access control statements & role definitions
│   ├── authSession.ts              # Server session helpers (redirect / throw)
│   ├── constants.ts                # App-wide constants & API_BASE_URL
│   ├── env.ts                      # Zod-validated environment variables
│   ├── query-client.ts             # TanStack QueryClient default configuration
│   ├── smtp.ts                     # [Built-in backend] Nodemailer transport & transactional email helpers
│   └── utils.ts                    # Pure helper functions (e.g. cn, formatDate, getInitials, resolveFileUrl)
│
├── queries/
│   ├── <domain>.api.ts             # Typed Axios requests using @/lib/api
│   └── <domain>.queries.ts         # Query key factories, options builders, use*Query & use*Mutation hooks
│
├── schemas/
│   └── <domain>.schema.ts          # Zod create/patch schemas & inferred input types
│
└── types/
    ├── index.ts                    # Generic shared types (PaginatedResponse<T>, ApiErrorResponse, ApiErrorCode, ErrorDetails)
    └── <domain>.ts                 # Pure domain TypeScript interfaces decoupled from ORM
```

---

## 4. Layer Conventions

### Routing & Request Gating (`app/` & `proxy.ts`)

- **`next.config.js`**: Enable `reactStrictMode: true`, `cacheComponents: true`, `partialPrefetching: true`, and configure Turbopack CSS loaders (`@tailwindcss/turbopack`) when using Tailwind v4.
- **Route Groups**:
  - `(marketing)`: Public pages sharing `MarketingNavbar`, `MarketingFooter`, and conversion/utility widgets.
  - `(auth)`: Login, registration, and password-reset flows.
  - `(dashboard)`: Protected portals (`/console` for admins/owners, `/<portal>` for standard users) sharing a platform shell (`PlatformSidebar`, `PlatformMobileHeader`).
- **Streaming & Suspense**: Wrap dynamic shell components (navbars, sidebars, mobile headers) in `<Suspense fallback={...}>` inside layouts, and use `export const instant = false;` where needed for dynamic routes.
- **`proxy.ts` (Next.js 16 Middleware Replacement)**:
  - Export `async function proxy(request: NextRequest)` and `export const config = { matcher: [...] }`.
  - Handle legacy path redirects, validate sessions via `auth.api.getSession({ headers: await headers() })`, redirect unauthenticated users to `/login`, and enforce role-based portal isolation (e.g., management roles cannot access user portals and vice versa).

### Authentication & RBAC (`lib/auth*.ts`)

- **`lib/authRoles.ts`**: Define access control statements and roles using `createAccessControl(defaultStatements)` from `better-auth/plugins`.
- **`lib/auth.ts`** *(built-in backend only)*: Configure `betterAuth` with `drizzleAdapter(db, { provider: "pg", schema: authSchema })`, `session.cookieCache` (e.g., 5-minute cache to reduce DB lookups), `admin` plugin, and `emailOTP` plugin delegating to `lib/smtp.ts`.
- **`lib/authClient.ts`**: Create `authClient` via `createAuthClient` with `adminClient` and `emailOTPClient` sharing `ac` and `authRoles` (pointing to the external backend URL when not using the built-in backend).
- **`lib/authSession.ts`**: Provide three server helpers:
  - `getServerSession()`: Reads session from `headers()` (via `auth.api.getSession` or forwarding cookies to the external backend).
  - `requireServerSessionOrRedirect(redirectTo = "/login")`: For Server Components and Layouts.
  - `requireServerSessionOrThrow()`: For Server Actions and Route Handlers.

### Database Layer (`database/`) *(Built-in Backend Only)*

- **`database/drizzle.ts`**: Cache the `pg.Pool` instance (`new Pool({ connectionString: env.DATABASE_URL })`) on `global.drizzlePoolCache` in non-production environments so hot reloads do not exhaust database connections. Merge `authSchema` and `appSchema` into a single `drizzle(pool, { schema })` export.
- **`database/app-schema.ts`**:
  - Define a reusable `timestamps()` helper (`createdAt`, `updatedAt` using `timestamp(..., { withTimezone: true }).defaultNow().$onUpdate(() => new Date())`).
  - Use explicit `pgEnum` definitions for domain states and add `index(...)` on status columns and foreign keys.
- **`drizzle.config.ts`**: Set `dialect: "postgresql"`, point `schema` to both `./database/auth-schema.ts` and `./database/app-schema.ts`, and output migrations to `./database/migrations`.

### API Route Handlers & Standardized Responses (`app/api/` & `lib/api-response.ts`) *(Built-in Backend Only)*

Every Route Handler follows a consistent 3-step pipeline:

1. **Authenticate & Authorize**: Verify `auth.api.getSession({ headers: request.headers })` and check `session.user.role`.
2. **Validate Input**: Parse JSON and run `schema.safeParse(body)`. Map Zod `fieldErrors` to `Record<string, string>` and return `ApiResponse.badRequest("Validation failed.", details)` on failure.
3. **Respond Uniformly**: Use `ApiResponse` static helpers (`ok`, `created`, `badRequest`, `unauthorized`, `forbidden`, `notFound`, `conflict`, `internalServerError`) so every error payload matches `{ code, message, details? }` (`ApiErrorResponse`).

```ts
import { NextResponse } from "next/server";
import type { ApiErrorCode, ErrorDetails } from "@/types";

export class ApiResponse {
  static ok<T>(data: T) {
    return NextResponse.json(data, { status: 200 });
  }

  static created<T>(data: T) {
    return NextResponse.json(data, { status: 201 });
  }

  static error(
    status: number,
    code: ApiErrorCode,
    message: string,
    details?: ErrorDetails,
  ) {
    return NextResponse.json(
      details ? { code, message, details } : { code, message },
      { status },
    );
  }

  static badRequest(
    message: string,
    details?: ErrorDetails,
    code: ApiErrorCode = "VALIDATION_ERROR",
  ) {
    return ApiResponse.error(400, code, message, details);
  }

  static unauthorized(
    message = "Authentication required. Please sign in.",
    details?: ErrorDetails,
  ) {
    return ApiResponse.error(401, "UNAUTHORIZED", message, details);
  }

  static forbidden(
    message = "Access denied. You do not have permission.",
    details?: ErrorDetails,
  ) {
    return ApiResponse.error(403, "FORBIDDEN", message, details);
  }

  static notFound(
    message = "The requested resource could not be found.",
    details?: ErrorDetails,
  ) {
    return ApiResponse.error(404, "RECORD_NOT_FOUND", message, details);
  }

  static conflict(
    message = "Conflict",
    details?: ErrorDetails,
    code: ApiErrorCode = "BUSINESS_RULE",
  ) {
    return ApiResponse.error(409, code, message, details);
  }

  static internalServerError(
    message = "Internal server error",
    details?: ErrorDetails,
  ) {
    return ApiResponse.error(500, "UNKNOWN_ERROR", message, details);
  }
}
```

### API Client & Error Normalization (`lib/api.ts`)

- Centralize the Axios instance (`api`), `ApiError` class, and `getApiErrorMessage` helper in `lib/api.ts` (matching the React architecture spec).
- Set `baseURL: `${API_BASE_URL}/api`` (where `API_BASE_URL` is `""` for built-in Next.js Route Handlers, or the external backend URL when decoupled).
- The response interceptor automatically normalizes structured `{ code, message, details? }` responses, raw HTTP status errors, and network/timeout failures into `ApiError` instances.
- Always use `getApiErrorMessage(error)` in mutation `onError` handlers and UI error states instead of manually inspecting Axios errors.

```ts
import axios, { AxiosError, type AxiosResponse } from "axios";
import type { ApiErrorResponse, ApiErrorCode, ErrorDetails } from "@/types";
import { API_BASE_URL } from "@/lib/constants";

/**
 * Standardized Frontend API Error class.
 * Automatically parsed from Next.js Route Handler or external backend error responses:
 * {
 *   code: "BUSINESS_RULE" | "RECORD_NOT_FOUND" | "VALIDATION_ERROR" | ...,
 *   message: string,
 *   details?: Record<string, string>
 * }
 */
export class ApiError extends Error implements ApiErrorResponse {
  readonly code: ApiErrorCode;
  readonly details?: ErrorDetails;
  readonly status?: number;
  readonly response?: AxiosResponse<ApiErrorResponse>;
  readonly isNetworkError: boolean;

  constructor(
    payload: ApiErrorResponse,
    status?: number,
    response?: AxiosResponse<ApiErrorResponse>,
    isNetworkError = false,
  ) {
    super(payload.message);
    this.name = "ApiError";
    this.code = payload.code;
    this.details = payload.details;
    this.status = status;
    this.response = response;
    this.isNetworkError = isNetworkError;

    // Preserve prototype chain for instanceof checks
    Object.setPrototypeOf(this, ApiError.prototype);
  }

  /**
   * Formats all validation or field errors into a readable summary string:
   * "field1: message1, field2: message2"
   */
  get formattedDetails(): string | undefined {
    if (!this.details || Object.keys(this.details).length === 0) {
      return undefined;
    }
    return Object.entries(this.details)
      .map(([field, msg]) => `${field}: ${msg}`)
      .join(", ");
  }
}

/**
 * Extracts a user-friendly error message from any caught error.
 */
export function getApiErrorMessage(
  error: unknown,
  fallback = "An unexpected error occurred",
): string {
  if (error instanceof ApiError) {
    if (error.details && Object.keys(error.details).length > 0) {
      return `${error.message} (${error.formattedDetails})`;
    }
    return error.message;
  }

  if (axios.isAxiosError(error)) {
    const data = error.response?.data as Partial<ApiErrorResponse> | undefined;
    if (data?.message) {
      return data.message;
    }
    if (error.response?.status === 401) {
      return "Authentication required. Please sign in.";
    }
    if (error.response?.status === 403) {
      return "Access denied. You do not have permission.";
    }
    if (error.response?.status === 404) {
      return "The requested resource could not be found.";
    }
    if (error.response?.status && error.response.status >= 500) {
      return "Internal server error. Please try again later.";
    }
    if (!error.response) {
      return "Could not connect to the backend API. Please make sure the server is running.";
    }
    return error.message || fallback;
  }

  if (error instanceof Error) {
    return error.message || fallback;
  }

  return fallback;
}

export const api = axios.create({
  baseURL: `${API_BASE_URL}/api`,
  headers: {
    "Content-Type": "application/json",
  },
  withCredentials: true,
  timeout: 10000,
});

// Response interceptor for automatic error extraction & normalization
api.interceptors.response.use(
  (response) => response,
  (error: AxiosError<ApiErrorResponse>) => {
    // 1. Structured backend error response: { code, message, details? }
    if (error.response?.data && typeof error.response.data === "object") {
      const data = error.response.data;
      if (typeof data.code === "string" && typeof data.message === "string") {
        return Promise.reject(
          new ApiError(
            {
              code: data.code,
              message: data.message,
              details: data.details,
            },
            error.response.status,
            error.response,
            false,
          ),
        );
      }
    }

    // 2. HTTP status error without structured body
    if (error.response) {
      const status = error.response.status;
      let code: ApiErrorCode = "UNKNOWN_ERROR";
      let message = "An error occurred";

      if (status === 401) {
        code = "UNAUTHORIZED";
        message = "Authentication required. Please sign in.";
      } else if (status === 403) {
        code = "FORBIDDEN";
        message = "Access denied. You do not have administrator permission.";
      } else if (status === 404) {
        code = "RECORD_NOT_FOUND";
        message = "The requested resource could not be found.";
      } else if (status >= 500) {
        code = "UNKNOWN_ERROR";
        message =
          "Internal server error. Please verify the database connection.";
      } else {
        code = "INVALID_REQUEST";
        message =
          error.response.statusText || error.message || "Request failed";
      }

      return Promise.reject(
        new ApiError({ code, message }, status, error.response, false),
      );
    }

    // 3. Network or connection failure (backend offline or timeout)
    const isTimeout = error.code === "ECONNABORTED";
    const message = isTimeout
      ? "Request timed out. Please check your network connection."
      : "Could not connect to the backend API. Please make sure the server is running.";

    return Promise.reject(
      new ApiError(
        {
          code: "UNKNOWN_ERROR",
          message,
        },
        undefined,
        undefined,
        true,
      ),
    );
  },
);
```

### Data Fetching (`queries/`)

Each domain has two paired files:

1. **`<domain>.api.ts`**:
   - Imports `api` from `@/lib/api`.
   - Exports async functions named `<action><Entity>Api` (e.g., `getItemsApi`, `createItemApi`). Errors are normalized automatically by `api`'s response interceptor.
2. **`<domain>.queries.ts`**:
   - Defines a query key factory (`<domain>QueryKeys`).
   - Defines reusable `queryOptions(...)` and `mutationOptions(...)` builders.
   - Exports `use<Entity>Query` and `use<Action>Mutation` hooks that invalidate `<domain>QueryKeys.all` in `onSuccess` and surface errors via `getApiErrorMessage(error)`.
   - Uses shared `queryClient` defaults from `lib/query-client.ts` (`staleTime: 60_000`, `retry: 1`, `refetchOnWindowFocus: false`).

### Validation (`schemas/`)

- One file per domain: `<domain>.schema.ts`.
- Export a create schema (`<domain>Schema`), a partial update schema (`patch<Domain>Schema = <domain>Schema.partial()`), and inferred types (`export type <Domain>FormData = z.infer<typeof <domain>Schema>`, `Patch<Domain>FormData`).
- Reuse these schemas in both `react-hook-form` (`zodResolver`) and built-in `app/api/` Route Handlers (`safeParse`).

### File Uploads (`app/api/upload/route.ts`)

- Guard with session + allowed roles.
- Validate `file` against an explicit MIME type allowlist and max size limit.
- Sanitize optional `folder` and filename, append a unique timestamp/random ID, write to `public/storage/<folder>/`, and return `{ url, filename, size, type }`.

### Styling, Fonts & Theming (`app/globals.css`, `app/layout.tsx`, `components/providers/`)

- Load fonts via `next/font/google` in `app/layout.tsx` and expose them as CSS variables.
- Use Tailwind v4 (`@import "tailwindcss";`, `@custom-variant dark (&:is(.dark *));`, `@theme inline`) with `oklch` CSS variables in `app/globals.css`.
- Wrap the app in `ThemeProvider` (persisting `light`/`dark` in `localStorage` with `prefers-color-scheme` fallback), `QueryProvider`, and `AppToaster` (`sonner` synced to `useTheme()`).

### Testing

- Co-locate unit and component tests alongside the source file they test (`<name>.test.ts` / `<Name>.test.tsx`) rather than in a separate top-level `tests/` directory.

---

## 5. Rules for AI Agents

1. **Stick to the canonical top-level folders**: Never create `src/services/`, `src/store/`, `src/utils/`, or `validations/`.
   - Routes & API handlers -> `app/` (`app/api/` only when using the built-in backend)
   - UI & feature components -> `components/` (`ui/`, `common/`, `providers/`, `marketing/`, `platform/`)
   - DB schemas & pooling -> `database/` *(built-in backend only)*
   - Clients, auth, responses & helpers -> `lib/`
   - API functions & TanStack Query hooks -> `queries/`
   - Zod schemas -> `schemas/`
   - Domain TypeScript interfaces -> `types/`
2. **Use `@/*` aliases and concrete imports**: Never generate `index.ts` barrel files inside `components/`, `queries/`, or `schemas/`.
3. **Always pair `.api.ts` and `.queries.ts`**: Do not call `api` or `axios` directly inside React components; always go through a hook in `queries/`.
4. **Share Zod schemas across client and server**: Define validation in `schemas/<domain>.schema.ts` and use it in `react-hook-form` (and `app/api/<domain>/route.ts` when using the built-in backend).
5. **Enforce auth and RBAC at every boundary**: Gate routes in `proxy.ts`, Server Components via `lib/authSession.ts`, and built-in API Route Handlers via `auth.api.getSession` + `ApiResponse.unauthorized()` / `ApiResponse.forbidden()`.
6. **Use `ApiResponse` and `ApiError` / `getApiErrorMessage`**: Return uniform `{ code, message, details? }` payloads from built-in Route Handlers and surface normalized client errors via `getApiErrorMessage(error)` from `@/lib/api`.

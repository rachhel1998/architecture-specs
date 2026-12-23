# React Project Architecture

A reusable React + TypeScript + Vite architecture and folder structure guide. Use this as the standard blueprint when scaffolding new React projects or instructing AI agents where to place files and how to structure modules.

---

## 1. Preferred Tech Stack & Libraries

Always use these libraries unless explicitly told otherwise:

- **Framework & Routing**: `react`, `typescript`, `vite`, `react-router-dom` (`createBrowserRouter`)
- **Server State & HTTP**: `@tanstack/react-query` + `axios` (never use raw `fetch` or `useEffect` for API calls)
- **Forms & Validation**: `react-hook-form`, `@hookform/resolvers`, `zod`
- **Styling & UI**: `tailwindcss`, `tailwind-merge` (with `clsx` in `src/lib/utils.ts`), `lucide-react` (icons), `sonner` (toasts)
- **UI Primitives**: `shadcn` *(recommended)* for `src/components/ui/`
- **Authentication**: `better-auth` *(recommended when the backend is Express or JavaScript/TypeScript)*

---

## 2. Core Principles

- **Domain & Portal Driven**: Group UI by audience/portal (`landing/`, `dashboard/`, `console/`, `common/`) and subdivide by feature rather than separating `pages/` and `components/` into distant trees.
- **Direct Concrete Imports**: Always import directly from the target file using the `@/*` path alias (e.g., `@/components/dashboard/orders/OrdersPage`). Do **not** use `index.ts` barrel files inside `components/`, `queries/`, or `schemas/` (only `src/types/index.ts` acts as a shared types entry).
- **Co-located Feature Sub-views**: Feature pages, modals, and tabs live together inside their feature folder.
- **Paired Data Layer**: Every API domain is split into a typed `<domain>.api.ts` file and a React Query `<domain>.queries.ts` file.
- **Strict Separation of Concerns**: Keep HTTP/client singletons and env config in `lib/`, server state in `queries/`, validation in `schemas/`, and UI in `components/`.
- **Pragmatic Client State**: Prefer URL search params (`useSearchParams`) for shareable UI state (filters, pagination, active tabs), local `useState`/`useReducer` for component state, and React Context in `common/providers/` for app-wide UI state.

---

## 3. Preferred Folder Structure

```text
.
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.app.json
├── vite.config.ts
├── public/                         # Static public assets (favicons, images, fonts)
└── src/
    ├── main.tsx                    # Application entry point
    ├── App.tsx                     # Root component wrapping <RouterProvider /> in <AppProviders />
    ├── App.css
    ├── index.css                   # Global styles & Tailwind entry
    ├── router.tsx                  # Centralized createBrowserRouter config & route guards
    │
    ├── components/                 # All UI, layout, and page components
    │   ├── ui/                     # Generic, domain-agnostic UI primitives (shadcn kebab-case)
    │   │   ├── badge.tsx
    │   │   ├── confirm.tsx
    │   │   ├── data-list.tsx
    │   │   ├── dialog.tsx
    │   │   └── stat-card.tsx
    │   │
    │   ├── common/                 # Cross-portal shared modules
    │   │   ├── auth/               # Auth pages, forms, and route guards (RoleGuard, PublicOnlyGuard)
    │   │   ├── hooks/              # Shared non-query React hooks (useDebounce, useMediaQuery, etc.)
    │   │   ├── layouts/            # Shell layouts (UserLayout, AdminLayout / ConsoleLayout)
    │   │   ├── navigation/         # Headers, footers, sidebars, mobile bottom bars, brand logo
    │   │   ├── providers/          # AppProviders (QueryClientProvider, Toaster, Auth/Theme context)
    │   │   └── <shared-feature>/   # Reusable domain widgets shared across portals
    │   │
    │   ├── landing/                # Public-facing marketing / landing pages
    │   │   └── LandingPage.tsx
    │   │
    │   ├── dashboard/              # Authenticated user portal (/dashboard/*)
    │   │   └── <feature>/          # Feature folder (e.g. home/, profile/, settings/, orders/)
    │   │       ├── <Feature>Page.tsx
    │   │       ├── <SubComponent>.tsx
    │   │       ├── tabs/           # Feature-scoped tab views (when needed)
    │   │       └── modals/         # Feature-scoped modal dialogs (when needed)
    │   │
    │   └── console/                # Admin / operator portal (/console/*)
    │       └── <feature>/          # Feature folder (e.g. overview/, users/, analytics/, config/)
    │           ├── Console<Feature>Page.tsx
    │           ├── tabs/           # Feature-scoped tab views
    │           └── modals/         # Feature-scoped modal dialogs
    │
    ├── lib/                        # Core singletons, clients & pure utilities
    │   ├── api.ts                  # Axios instance, interceptors, and ApiError class
    │   ├── auth.client.ts          # Auth SDK/session client
    │   ├── env.ts                  # Zod-validated import.meta.env configuration
    │   ├── query.client.ts         # TanStack QueryClient configuration
    │   ├── constants.ts            # App-wide constants & enums
    │   └── utils.ts                # Pure helper functions (e.g. cn, formatters)
    │
    ├── queries/                    # Server-state & API integration layer
    │   ├── <domain>.api.ts         # Typed Axios requests + request/response interfaces
    │   └── <domain>.queries.ts     # Query key factories, use*Query & use*Mutation hooks
    │
    ├── schemas/                    # Zod validation schemas & inferred form types
    │   └── <domain>.schema.ts
    │
    └── types/                      # Shared global TypeScript types
        └── index.ts                # Generic shared types (e.g. PaginatedResponse<T>)
```

---

## 4. Layer Conventions

### Routing (`src/router.tsx`)
- Define all routes centrally using `createBrowserRouter`.
- Lazy-load portal/feature pages (`React.lazy` or `lazy` route option) and attach route-level `errorElement` boundaries.
- Group routes by portal/access level:
  - Public routes (`/`, `/login`, `/register`, etc.) — wrap auth-only pages in `PublicOnlyGuard`.
  - User portal (`/dashboard/*`) — wrap in `RoleGuard` + `UserLayout`.
  - Admin portal (`/console/*`) — wrap in `RoleGuard` + `ConsoleLayout`.

### Components (`src/components/`)
- **`ui/`**: Pure, reusable UI primitives with zero business or API logic. Keep kebab-case filenames (`badge.tsx`, `dialog.tsx`) to match `shadcn` CLI output.
- **`common/`**: Shared layouts, navigation, auth flows/guards, providers, shared non-query hooks (`common/hooks/`), and any domain widget used in more than one portal.
- **`dashboard/` & `console/`**:
  - No separate `src/pages/` directory — pages live inside their feature folder.
  - Keep simple features flat (`<Feature>Page.tsx` + 1–2 helper components).
  - Add `tabs/` and `modals/` subfolders inside a feature folder as soon as it has tab panels or modal dialogs.
  - Co-locate feature-specific hooks inside the feature folder; move them to `common/hooks/` only when shared across features/portals.
  - Prefix admin portal pages with `Console` (e.g., `ConsoleUsersPage.tsx`, `ConsoleConfigPage.tsx`).

### Data Fetching (`src/queries/`)
Each backend domain has two paired files:
1. **`<domain>.api.ts`**:
   - Imports `api` from `@/lib/api`.
   - Defines request/response TypeScript interfaces.
   - Exports async functions named `<action><Entity>Api` (e.g., `getUsersApi`, `createOrderApi`).
2. **`<domain>.queries.ts`**:
   - Defines a query key factory (`<domain>QueryKeys`).
   - Exports TanStack Query hooks named `use<Entity>Query` and `use<Action>Mutation`.
   - Invalidates relevant query keys in `onSuccess` of mutations.

### Validation (`src/schemas/`)
- One file per domain: `<domain>.schema.ts`.
- Export both the Zod schema (`<name>Schema`) and its inferred TypeScript type (`export type <Name>FormData = z.infer<typeof <name>Schema>`).

### Infrastructure & Types (`src/lib/` & `src/types/`)
- `src/lib/` holds client singletons (`api.ts`, `auth.client.ts`, `query.client.ts`), Zod-validated `env.ts` (never read `import.meta.env` directly outside `env.ts`), `constants.ts`, and pure utilities (`utils.ts`).
- `src/types/index.ts` holds only cross-domain shared interfaces (e.g., `PaginatedResponse<T>`, `ApiErrorResponse`, `ApiErrorCode`, `ErrorDetails`). Domain-specific API types belong in `src/queries/<domain>.api.ts`.

### API Client & Error Normalization (`src/lib/api.ts`)
- Centralize the Axios instance (`api`), `ApiError` class, and `getApiErrorMessage` helper in `src/lib/api.ts`.
- The response interceptor normalizes all failures—structured backend domain errors (`{ code, message, details? }`), raw HTTP status errors, and network/timeout failures—into `ApiError` instances.
- Always use `getApiErrorMessage(error)` in mutation `onError` handlers and UI error states instead of manually inspecting Axios errors.

```ts
import axios, { AxiosError, type AxiosResponse } from "axios";
import type { ApiErrorResponse, ApiErrorCode, ErrorDetails } from "@/types";
import { API_BASE_URL } from "@/lib/constants";

/**
 * Standardized Frontend API Error class.
 * Automatically parsed from backend Express domain error responses:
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

### Shared Utilities (`src/lib/utils.ts`)
- Centralize small, stateless cross-app helpers in `src/lib/utils.ts` rather than creating a separate `src/utils/` directory:
  - **`cn(...inputs: ClassValue[])`**: Tailwind class merger (`twMerge(clsx(inputs))`).
  - **`copyToClipboard(text, successMessage?)`**: Copies text via `navigator.clipboard` with `sonner` toast feedback.
  - **`formatDate(dateInput, options?)`**: Safe date formatting (`"MMM D, YYYY"` with optional `includeTime` and `fallback`) so invalid/null dates never throw in UI components.
  - **`getInitials(value?, fallback?)`**: Extracts 1–2 uppercase initials from a label or identifier (e.g., `getInitials(name || email)`) for avatar fallbacks.
  - **`resolveFileUrl(url?)`**: Passes through absolute (`http://`, `https://`), `data:`, and `blob:` URLs, and prefixes relative backend asset paths with `API_BASE_URL`.
  - Thin domain-specific formatting/URL wrappers (e.g., `formatMemberSince`, `getReferralLink`) can also live here when reused across portals.

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";
import { toast } from "sonner";
import { API_BASE_URL } from "@/lib/constants";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

export async function copyToClipboard(
  text: string,
  successMessage = "Copied to clipboard",
): Promise<void> {
  if (!text) return;
  try {
    await navigator.clipboard.writeText(text);
    if (successMessage) {
      toast.success(successMessage);
    }
  } catch {
    toast.error("Failed to copy to clipboard");
  }
}

export function formatDate(
  dateInput?: Date | string | null,
  options?: { includeTime?: boolean; fallback?: string },
): string {
  const fallback = options?.fallback ?? "—";
  if (!dateInput) return fallback;
  try {
    const d = new Date(dateInput);
    if (isNaN(d.getTime())) return fallback;
    if (options?.includeTime) {
      return d.toLocaleDateString("en-US", {
        month: "short",
        day: "numeric",
        year: "numeric",
        hour: "2-digit",
        minute: "2-digit",
      });
    }
    return d.toLocaleDateString("en-US", {
      month: "short",
      day: "numeric",
      year: "numeric",
    });
  } catch {
    return fallback;
  }
}

export function getInitials(
  value?: string | null,
  fallback = "?",
): string {
  const trimmed = value?.trim();
  if (!trimmed) return fallback.toUpperCase();

  const parts = trimmed.split(/\s+/);
  if (parts.length >= 2) {
    return parts
      .slice(0, 2)
      .map((part) => part[0])
      .join("")
      .toUpperCase();
  }

  return trimmed.slice(0, 2).toUpperCase();
}

export function resolveFileUrl(url?: string | null): string {
  if (!url) return "";
  if (
    url.startsWith("http://") ||
    url.startsWith("https://") ||
    url.startsWith("data:") ||
    url.startsWith("blob:")
  ) {
    return url;
  }
  return `${API_BASE_URL}${url.startsWith("/") ? "" : "/"}${url}`;
}
```

### Testing
- Co-locate unit and component tests alongside the source file they test (`<name>.test.ts` / `<Name>.test.tsx`) rather than in a separate top-level `tests/` directory.

---

## 5. Rules for AI Agents

1. **Stick to the canonical top-level folders**: Never create `src/pages/`, `src/hooks/`, `src/services/`, `src/store/`, or `src/utils/`.
   - Pages & feature UI -> `src/components/<portal>/<feature>/`
   - API calls & React Query hooks -> `src/queries/`
   - Form & input validation -> `src/schemas/`
   - Clients, constants & helpers -> `src/lib/`
   - Cross-domain types -> `src/types/index.ts`
2. **Use `@/` aliases and concrete imports**: Never generate `index.ts` barrel files inside `components/`, `queries/`, or `schemas/`.
3. **Keep features self-contained**: Place feature-specific dialogs in `<feature>/modals/` and tab views in `<feature>/tabs/`.
4. **Always pair `.api.ts` and `.queries.ts`**: Do not call `api.*` directly inside React components; always go through a hook in `src/queries/`.
5. **Register every page in `src/router.tsx`**: Apply the appropriate layout (`UserLayout`, `ConsoleLayout`) and guard (`RoleGuard`, `PublicOnlyGuard`).

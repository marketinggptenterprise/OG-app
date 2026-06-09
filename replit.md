# Social Media Poster Designer

## Overview

A full-stack Social Media Poster Designer for Google My Business (GMB) posts. Users can manage multiple business profiles, generate AI-powered posters using Google Gemini's image model, generate local SEO keywords, and create optimized post captions.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (ESM bundle)
- **Frontend**: React + Vite
- **Auth**: Replit Auth (OIDC with PKCE)
- **AI**: Google Gemini via Replit AI Integrations (gemini-3-pro-image-preview for posters, gemini-3-flash-preview for text)

## Structure

```text
artifacts/
├── api-server/         # Express API server
│   └── src/
│       ├── routes/
│       │   ├── auth.ts          # OIDC auth routes
│       │   ├── businesses.ts    # Business profile CRUD
│       │   ├── posters.ts       # Poster generation & storage
│       │   └── ai.ts            # Keywords & caption generation
│       ├── middlewares/
│       │   └── authMiddleware.ts
│       └── lib/auth.ts          # Session management
├── poster-designer/    # React + Vite frontend
│   └── src/
│       ├── pages/
│       │   ├── login.tsx        # Login page
│       │   ├── dashboard.tsx    # Main dashboard
│       │   ├── designer.tsx     # Poster generation UI
│       │   ├── gallery.tsx      # Poster history
│       │   ├── copywriter.tsx   # Keywords & captions
│       │   └── businesses/     # Business profile management
│       └── hooks/               # Data fetching hooks
lib/
├── api-spec/           # OpenAPI spec + Orval config
├── api-client-react/   # Generated React Query hooks
├── api-zod/            # Generated Zod schemas
├── db/                 # Drizzle ORM schema + DB connection
│   └── src/schema/
│       ├── auth.ts          # Users & sessions tables
│       └── businesses.ts    # Business profiles & posters tables
├── integrations-gemini-ai/  # Gemini AI client
└── replit-auth-web/    # Browser auth hooks (useAuth)
```

## Key Features

- **Auth**: Replit OIDC login. `useAuth()` from `@workspace/replit-auth-web`. Login via `/api/login`, logout via `/api/logout`.
- **Business Profiles**: CRUD with logo upload. Logos stored as base64 data URLs in DB.
- **Poster Generation**: `POST /api/posters` - sends business logo + optional reference image to Gemini `gemini-3-pro-image-preview` model. Returns base64 image.
- **Keywords**: `POST /api/ai/keywords` - Gemini flash generates local SEO keywords and hashtags.
- **Captions**: `POST /api/ai/caption` - Gemini flash writes optimized GMB captions.

## Environment Variables

- `DATABASE_URL` - PostgreSQL connection string (auto-set by Replit)
- `AI_INTEGRATIONS_GEMINI_BASE_URL` - Gemini proxy URL (auto-set by Replit AI integration)
- `AI_INTEGRATIONS_GEMINI_API_KEY` - Gemini proxy key (auto-set by Replit AI integration)

## Running Locally

```bash
# Install all packages
pnpm install

# Push DB schema
pnpm --filter @workspace/db run push

# Run codegen
pnpm --filter @workspace/api-spec run codegen

# Start API server
pnpm --filter @workspace/api-server run dev

# Start frontend
pnpm --filter @workspace/poster-designer run dev
```

# Deployment Notes

## Recommended: Render

This project is a pnpm monorepo with an Express API, PostgreSQL database, and Vite React frontend. The simplest deployment is one Render web service that builds the frontend and API, then serves both from Express.

Use the included `render.yaml` blueprint.

Required environment variables:

- `DATABASE_URL`: supplied by the Render PostgreSQL database in the blueprint.
- `GEMINI_API_KEY`: your Google Gemini API key.
- `ISSUER_URL`: OIDC issuer URL. The Replit default is `https://replit.com/oidc`, but production outside Replit should use your chosen auth provider.
- `REPL_ID`: currently used as the OIDC client ID. Rename this later if you move away from Replit Auth.

Build command:

```bash
corepack enable && pnpm install --frozen-lockfile && pnpm run build:render
```

Start command:

```bash
pnpm run start:render
```

## Important Replit Migration Items

- Authentication is still Replit OIDC-shaped. For a real Vercel or Render production app, replace it with Auth0, Clerk, Google OAuth, or another OIDC provider and update the client ID env var naming.
- The AI integration now supports direct `GEMINI_API_KEY`, so Replit's AI proxy variables are not required outside Replit.
- PostgreSQL is required. Run the Drizzle schema push before first production use if your deployment process does not run migrations automatically:

```bash
pnpm --filter @workspace/db run push
```

## Vercel Split Option

Vercel can host the React frontend, but the Express API should stay on Render or another Node server. In that setup, add a frontend API base URL and configure CORS for the Vercel domain. This repo is currently configured for the simpler single Render service.

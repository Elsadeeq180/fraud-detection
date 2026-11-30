# AGENTS.md

## Project Context

This is a user-owned application repository. Treat it as application code, keep changes focused on the user's request, and preserve existing project conventions.

Start with `README.md` for local setup, environment variables, and publish workflow.

## Key Files

- `src/`: frontend application source.
- `vite.config.js`: Vite config.
- `.env.local`: local-only environment values; never commit secrets.

## Working Notes

- Use `npm run dev` for local frontend development.
- Prefer the existing project structure and conventions over introducing new tooling.
- Run the relevant checks from `package.json` before finishing code changes.

# Agents

## Cursor Cloud specific instructions

### Project Overview

Vendor Tracker is a full-stack serverless CRUD app (Next.js frontend + AWS CDK backend). See `README.md` for architecture details.

### Services

| Service | Path | Dev command | Notes |
|---------|------|-------------|-------|
| Frontend (Next.js) | `frontend/` | `npm run dev` | Runs on port 3000. Shows Amplify auth UI. |
| Backend (AWS CDK) | `backend/` | N/A (serverless) | No local emulation. Tests run via `npm test`. |

### Running checks (CI parity)

These match `.github/workflows/pr-check.yml`:

```bash
# Backend tests
cd backend && npm test

# Frontend type-check
cd frontend && npx tsc --noEmit

# Frontend lint
cd frontend && npm run lint
```

### Important notes

- **No local backend**: There is no local DynamoDB/Lambda emulation. The backend only runs in AWS. Frontend can run locally but API calls require a deployed backend.
- **Lint has a pre-existing error**: `app/page.tsx` has an `@typescript-eslint/no-explicit-any` violation that exists on `master`. `npm run lint` exits non-zero because of this.
- **Frontend env vars**: `NEXT_PUBLIC_API_URL` in `frontend/.env.local` and Cognito IDs in `frontend/app/providers.tsx` must point to a deployed stack for full functionality. The dev server starts fine without them (shows auth UI).
- **Backend build**: `npm run build` in `backend/` runs `tsc`. The CDK stack uses esbuild for Lambda bundling at deploy time.
- **Node version**: Requires Node >= 18. The CI uses Node 18.

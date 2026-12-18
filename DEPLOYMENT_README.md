# PatientTriage.ai deployment

## GitHub
Upload/push the entire repository root. Keep `backend/`, `frontend/`, `model/`, and `data/` at the root level.

## Northflank backend
- Create a service from this GitHub repository.
- Build type: Dockerfile.
- Build context: `/` (repository root).
- Dockerfile path: `backend/Dockerfile`.
- Expose port `8000` over HTTP and enable a public domain.
- Health check path (if configured): `/api/health`.

Test the public URL at `/`, `/docs`, and `/api/health`.

## Frontend configuration and Vercel
1. Replace `window.API_BASE_URL` in `frontend/config.js` with the Northflank public URL, without a trailing slash.
2. Commit and push that change to GitHub.
3. Import the same GitHub repository into Vercel.
4. Set Root Directory to `frontend`; framework preset `Other`; leave build command and output directory empty/default for this static HTML site.
5. Deploy and open the Vercel domain.

The browser calls the Northflank API over HTTPS. The backend currently uses in-memory queue state, so a backend restart clears the live simulation. This is a demonstration prototype, not a clinically validated medical device.

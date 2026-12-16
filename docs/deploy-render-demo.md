# Demo deployment on Render

This repository includes a Render Blueprint for a Laravel demo backed by PostgreSQL. It builds the frontend and PHP dependencies in Docker, generates `APP_KEY` in Render, connects `DB_URL` to the hosted database, and runs migrations when the web service starts.

## Important limits

- Render's free PostgreSQL database expires 30 days after creation.
- The free web service sleeps after 15 minutes without traffic.
- The web service filesystem is temporary. Uploaded CVs and other local files can disappear after a restart or deploy.
- Do not use this demo for real personal data, CVs, or production traffic. Do not run seeders with shared/default credentials.

## Deploy

1. Commit and push the deployment files to a branch in the GitHub repository. Do not push secrets or `.env` files.
2. Sign in to Render and create a Blueprint from that repository and branch.
3. Review the Blueprint: it creates one free web service and one free PostgreSQL database in Singapore. Approve only the repository access needed for this deployment.
4. Wait for the first deployment, then open the web service URL shown in the Render dashboard.
5. Verify `/up`, the public pages, and login/registration flows. Use fictional test data only.

The application currently defaults to SQLite locally; the Blueprint explicitly sets `DB_CONNECTION=pgsql`. No production data is copied or seeded.

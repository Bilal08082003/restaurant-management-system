# Installation and Deployment Preparation

See README for local startup. Backend build/start is `npm start` from `server`; Vite build is `npm run build` and output is `dist`. Set production `NODE_ENV`, `PORT`, private Atlas URI with database `restaurant_management`, long JWT secret, and exact `CLIENT_ORIGIN`; set Vite `VITE_API_URL` to the deployed API `/api`. Health check `/api/health`.

No deployment is configured. Verify provider pricing and free-tier terms before selection and serve behind HTTPS.

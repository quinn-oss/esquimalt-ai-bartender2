# Esquimalt AI Bartender — Difford's Guide + CORS Pre-Applied
- Backend includes CORS headers so Shopify can call it directly.
- Optional Difford's Guide search links (no scraping).

## Deploy
1) Create a free Vercel project and import this folder.
2) In **Settings → Environment Variables**, add `OPENAI_API_KEY`.
3) Deploy. Endpoint: `https://YOUR-PROJECT.vercel.app/chat`

## Shopify
1) Open `widget.html`, copy all, paste into **Custom Liquid** in your theme.
2) Set `BACKEND_URL` to your deployed `/chat` endpoint.
3) (Optional) Toggle Difford's Guide suggestions with `INCLUDE_EXTERNAL`.

## Update recipes
Replace `backend/recipes.json` with your full dataset, redeploy.

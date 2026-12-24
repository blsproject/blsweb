# Brick Label Studio Website (marketing site)

- Imported from `marketing-site/` in the Brick Label Studio app project (`Workspace/arena-build-project_FO-nJ606U2U0tctyy1uVHdud_-XuwULR`).
- Stack: React + Vite + Tailwind frontend (`src/`), minimal FastAPI static server (`main.py`) serving `dist/` with SPA fallback. No API routes; editable content is fetched client-side from the app API (`VITE_CONTENT_API_URL`).
- `start.sh`: uvicorn on APP_PORT+100, Vite dev on APP_PORT (strictPort). Publishing via `.workshop/deploy.json`.
- Note: `.gitignore` lists `start.sh` (inherited from source), so it is untracked.
- Favicon: `public/favicon.svg` (blue 1x1 brick), linked in `index.html`.
- Cannot edit the app project from here; give ready-to-paste instructions for the app project session instead.

## Git
- Remote: `origin` = https://github.com/blsproject/blsweb (repo moved from bricklabelstudio/blsweb). Branch `main`.
- Local git identity: `Workshop <workshop@local>` (matches source project).
- Use `git --no-pager` to avoid pager interruptions.
- Auth: GitHub connector prefix BRICKL (`BRICKL_GITHUB_TOKEN`). Token is NOT stored in the remote URL/config; push with a one-shot header:
  `AUTH=$(printf 'x-access-token:%s' "$BRICKL_GITHUB_TOKEN" | base64 -w0); git -c http.https://github.com/.extraheader="AUTHORIZATION: basic $AUTH" push origin main`
- Only push when the user asks.
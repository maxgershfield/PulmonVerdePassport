# Pulmón Verde — Skybox Conservation Passport

Static single-page app: full-screen Blockade Labs equirectangular jungle (360°) with the conservation passport HUD. **User interface defaults to Spanish (es).**

## Canonical source

Developed inside the **OASIS_CLEAN** monorepo:

`Pulmon_Verde/portals/public/conservation-passport.html`

Copy here is served as **`index.html`** so the site root loads the passport on Vercel.

## Local preview

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/` (use `?demo=1` to skip the gate screen).

## Vercel

Import this GitHub repo in [Vercel](https://vercel.com): framework preset **Other**, or leave defaults; no build command is required. Output directory is the repository root (static `index.html`).

Optional env vars are only needed if you wire production APIs (bridge URL, OASIS); the page works standalone with its default jungle skybox URL.

## Regenerate jungle skybox

From **OASIS_CLEAN** `worldgen-oasis-demo` (API key in `.env` only, never in HTML):

```bash
cd worldgen-oasis-demo
python demo_blockade_pulmon_jungle.py
```

Then open this site with `?skyboxUrl=<url-encoded file_url>`.

# Tecnologia

## Stack aggiornato

- React 18
- Vite 8
- @vitejs/plugin-react 6
- lucide-react
- Hosting statico: Cloudflare Pages

## Architettura

- `index.html`: landing pubblica
- `index-app.html`: shell editor React
- `src/main.jsx`: bootstrap app
- `src/App.jsx`: logica applicativa principale

Nessun backend applicativo e nessun database.

## Build

Comandi principali:

```bash
npm install
npm run build
```

Vite e configurato in modalita multi-page (`index.html` + `index-app.html`).

## Cloudflare

File chiave deploy:
- `public/_headers`
- `public/_redirects`

Redirect correnti:
- `/app -> /` (302)
- `/editor -> /` (302)

## Sicurezza

Header hardening configurati con CSP, frame protection, policy per feature browser e referrer policy stretta.

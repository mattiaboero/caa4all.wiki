# Tecnologia
 
## Stack
 
- **React 18** — interfaccia utente
- **Vite 5** — bundler e dev server
- **Lucide React** — icone
- **Lexend** (Google Fonts) — tipografia
- **SVG inline** — simboli della libreria (generati da codice, sostituibili con file esterni)
 
Nessun backend. Nessun database. Tutto gira nel browser dell'utente.
 
## Hosting
 
- **Cloudflare Pages** — hosting statico con CDN globale, banda illimitata, HTTPS automatico
- **GitHub** — repository del codice sorgente
- Deploy automatico: ogni push su GitHub attiva una compilazione su Cloudflare Pages
 
## Dominio
 
caa4all.org, registrato su Cloudflare Registrar. DNS gestito da Cloudflare.
 
## Struttura del progetto
 
```
caa4all/
├── index.html              ← entry point con meta SEO e Open Graph
├── package.json            ← dipendenze e script
├── vite.config.js          ← configurazione Vite
├── public/
│   ├── robots.txt          ← indicizzazione motori di ricerca
│   ├── sitemap.xml         ← mappa del sito per Google
│   ├── site.webmanifest    ← manifest per PWA / home screen
│   ├── _headers            ← header di sicurezza per Cloudflare
│   ├── _redirects          ← routing SPA per Cloudflare
│   ├── favicon.svg         ← favicon
│   └── og-image.png        ← anteprima condivisioni social
└── src/
    ├── main.jsx            ← entry point React
    └── App.jsx             ← tutta l'applicazione (componente unico)
```
 
## Sicurezza
 
L'app non raccoglie dati e non imposta cookie di profilazione. L'unica risorsa esterna è Google Fonts (Lexend).
 
Header di sicurezza configurati su Cloudflare:
 
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY` (protezione clickjacking)
- `Referrer-Policy: no-referrer-when-downgrade`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`
- `Content-Security-Policy` che limita le sorgenti di script, stili, font e immagini
 
Validazione dei file caricati: oltre al controllo del MIME type, l'app verifica i magic bytes (firma binaria) dei file per accertarsi che siano effettivamente JPEG o PNG. Limite di dimensione: 2 MB, massimo 10.000×10.000 pixel. Limite simboli: 200 per mappa.
 
## PDF
 
L'esportazione PDF viene generata interamente nel browser senza librerie esterne. Il codice costruisce un file PDF valido (struttura minimale PDF 1.4) con l'immagine della mappa compressa in JPEG e adattata al formato pagina (A4 o A3) con margini.
 
## Nota sull'AI
 
Il codice dell'app è stato scritto con l'assistenza di Claude (Anthropic). La direzione del progetto, il design dell'interfaccia, il principio dei simboli e tutte le decisioni di prodotto sono di Mattia Boero.
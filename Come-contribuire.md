# Come contribuire

Contributi utili sono benvenuti su simboli, accessibilita, bugfix e documentazione.

## Canali

- Issue GitHub: <https://github.com/mattiaboero/caa4all/issues>
- Email: `info@caa4all.org`

## Prima di aprire una PR

1. Apri issue (soprattutto per modifiche grandi).
2. Mantieni PR piccola e focalizzata.
3. Esegui build locale:

```bash
npm run build
```

4. Verifica almeno:
- upload mappa
- posizionamento simboli
- undo
- export PNG/PDF
- accessibilita base tastiera

## Contributi simboli

Per nuovi simboli o redesign:
- mantieni canvas `80x80`
- rispetta palette categoria
- privilegia riconoscibilita immediata
- aggiorna zip `simboli-caa4all.zip`

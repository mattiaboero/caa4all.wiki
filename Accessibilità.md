# Accessibilita

CAA4all punta a essere usabile anche senza mouse e con tecnologie assistive.

## Supporto corrente

- Tab per navigazione
- Enter per attivazione controlli
- Canc/Backspace per rimozione simboli
- Ctrl/Cmd+Z per undo
- Skip link verso mappa
- `role="alert"` per errori e feedback critici
- Etichette ARIA sui controlli principali
- Palette e indicatori categoria leggibili anche con daltonismo

## Stato e limiti

L'accessibilita e buona per i flussi principali, ma restano miglioramenti possibili su:
- interazione simboli in mappa completamente da tastiera
- annunci screen reader piu granulari nel canvas editor

## Verifica consigliata

- test da tastiera end-to-end
- test con screen reader (VoiceOver/NVDA)
- test contrasto e leggibilita a bassa scala

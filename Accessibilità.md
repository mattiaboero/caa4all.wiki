# Accessibilità
 
Un'app che parla di accessibilità deve essere accessibile lei stessa. Ecco cosa è stato fatto e cosa resta da fare.
 
## Navigazione da tastiera
 
Tutta l'interfaccia si può usare senza mouse:
 
- **Tab** per spostarsi tra gli elementi interattivi
- **Invio** per attivare pulsanti e per aggiungere un'etichetta a un simbolo selezionato
- **Canc / Backspace** per rimuovere un simbolo dalla mappa
- **Ctrl+Z / Cmd+Z** per annullare l'ultima azione
- **Escape** per chiudere i modali (Il progetto, Privacy, Cookie)
 
Un "skip link" invisibile compare premendo Tab come primo elemento: porta direttamente alla mappa saltando header e sidebar.
 
## Screen reader
 
Ogni pulsante e ogni elemento interattivo ha un attributo `aria-label` che descrive la sua funzione. Le categorie nella sidebar hanno `aria-expanded` per indicare se sono aperte o chiuse. I messaggi di errore hanno `role="alert"` e vengono annunciati automaticamente. I simboli posizionati sulla mappa hanno `role="button"` con il nome del simbolo e l'eventuale etichetta.
 
L'attributo `lang` sull'elemento radice si aggiorna automaticamente quando si cambia lingua dall'interfaccia.
 
## Daltonismo
 
L'app usa la palette Okabe-Ito su tutta l'interfaccia e sui simboli. Ogni categoria ha anche una forma diversa (cerchio, quadrato, triangolo, rombo, esagono) come riferimento visivo indipendente dal colore.
 
I simboli stessi usano icone bianche su sfondo colorato: il contrasto resta alto con tutti i cinque colori della palette.
 
## Font
 
L'interfaccia usa Lexend, un font progettato per migliorare la velocità di lettura. La dimensione minima del testo nell'interfaccia è 9px per le etichette dei simboli nella sidebar, 11-12px per il resto.
 
## Focus visibile
 
Ogni elemento interattivo mostra un contorno blu (#0072B2) quando riceve il focus da tastiera. Il contorno è sempre visibile e non viene nascosto.
 
## Cosa manca ancora
 
- Navigazione dei simboli sulla mappa con le frecce direzionali (per ora si possono selezionare con Tab ma non spostare con la tastiera)
- Testo alternativo più dettagliato per le immagini dei simboli nella libreria
- Test con utenti reali che usano tecnologie assistive
 
Segnalazioni e suggerimenti sull'accessibilità: info@caa4all.org
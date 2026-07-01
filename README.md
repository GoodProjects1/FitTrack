# Forma — Tracker allenamenti

App per tracciare gli allenamenti di casa (petto, braccia, addome) e la corsa.
Funziona nel browser, si installa sul telefono e salva i dati **sul tuo dispositivo**.

## Cosa c'è dentro

| File | A cosa serve |
|------|--------------|
| `index.html` | L'app completa (è tutto qui dentro) |
| `manifest.json` | Permette di installarla come app |
| `service-worker.js` | Fa funzionare l'app anche offline |
| `icon-180.png` / `icon-192.png` / `icon-512.png` | Icone dell'app |
| `favicon-64.png` | Icona della scheda del browser |
| `.nojekyll` | Dice a GitHub di pubblicare i file così come sono |

---

## Pubblicarla con GitHub (dal telefono o dal computer)

Non serve installare nulla: si fa tutto dal sito di GitHub.

1. **Crea un account** su https://github.com (se non ce l'hai).
2. In alto a destra premi **+** → **New repository**.
3. Dai un nome, ad esempio `forma`, lascialo **Public**, premi **Create repository**.
4. Nella pagina del repository vuoto premi **uploading an existing file** (oppure **Add file → Upload files**).
5. **Trascina tutti i file** di questa cartella (incluso `.nojekyll`) e premi **Commit changes**.
6. Vai su **Settings** (in alto) → **Pages** (menu a sinistra).
7. Alla voce *Branch* scegli **main** e cartella **/ (root)**, poi **Save**.
8. Aspetta circa un minuto: comparirà un link tipo
   `https://TUONOME.github.io/forma/`. Quello è l'indirizzo della tua app.

> Se il file `.nojekyll` non si carica (a volte i file che iniziano con un punto vengono nascosti), puoi crearlo direttamente su GitHub: **Add file → Create new file**, nome `.nojekyll`, lascia vuoto, **Commit**.

---

## Aprirla e installarla su iPhone (Safari)

1. Apri il link `https://TUONOME.github.io/forma/` in **Safari**.
2. Premi il pulsante **Condividi** (il quadrato con la freccia in basso).
3. Scorri e scegli **Aggiungi a Home**.
4. Conferma: l'icona di Forma compare nella schermata Home come una vera app, a tutto schermo.

Su **Android (Chrome)**: menu **⋮** → **Aggiungi a schermata Home**.

---

## Note utili

- **I dati sono salvati sul dispositivo** (nel browser, tramite `localStorage`): allenamenti completati, note e modifiche restano lì. Cambiando telefono o cancellando i dati del browser, si perdono.
- **Foto degli esercizi**: provengono da una raccolta di pubblico dominio (free-exercise-db) e si caricano da internet. Al primo avvio serve la connessione; dopo, le immagini già viste restano in cache e funzionano anche offline grazie al service worker. Se una foto non si carica, compare un disegno di riserva.
- Tutto il resto dell'app (incluso React) è dentro `index.html`: non carica librerie esterne, quindi parte veloce e senza avvisi.
- **Aggiornare l'app**: ricarica gli stessi file su GitHub (Add file → Upload files, sovrascrivendo). Sul telefono potrebbe servire chiudere e riaprire l'app per vedere le novità.

## Come si usa

- **Settimana**: vedi l'allenamento di oggi e tutta la settimana. Tocca un giorno per aprire l'allenamento; "+ Aggiungi" per assegnargli una scheda (anche la corsa).
- Dentro un allenamento, tocca un esercizio per vedere **foto (inizio e fine del movimento) + istruzioni "come si esegue" + consiglio**. Inserisci ripetizioni e kg, spunta i fatti, scrivi le note e premi **Completa e registra**.
- **Libreria**: tutte le schede pronte (Forza e Corsa) e tutti gli esercizi. Tocca un esercizio per vederne foto e istruzioni. Da qui crei nuove schede/esercizi e modifichi quelle esistenti.
- **Progressi**: cronologia, costanza settimanale e note delle sessioni.

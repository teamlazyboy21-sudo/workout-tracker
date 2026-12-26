WORKOUT TRACKER — PACCHETTO PER PUBBLICAZIONE

FILE
- index.html: app mobile
- manifest.webmanifest: configurazione installazione
- sw.js: cache offline di base
- apple-touch-icon.png: icona Home iPhone

PUBBLICAZIONE GRATUITA CON GITHUB PAGES (da iPhone)
1. Crea/accedi a un account su https://github.com/.
2. Crea un nuovo repository chiamato workout-tracker. Con GitHub Free deve essere pubblico per usare Pages. Non inserire dati personali o allenamenti nel repository: qui vanno solo i file dell'app.
3. Apri il repository > Add file > Upload files. Estrai questo ZIP nell'app File dell'iPhone e carica i quattro file contenuti, non lo ZIP.
4. Conferma con Commit changes.
5. Nel repository apri Settings > Pages. In Build and deployment scegli Deploy from a branch, branch main e cartella /(root), poi Save.
6. Attendi la pubblicazione e apri l'indirizzo mostrato da GitHub Pages (di solito https://NOMEUTENTE.github.io/workout-tracker/).
7. In Safari apri l'indirizzo > Condividi > Aggiungi alla schermata Home. Se compare, attiva “Apri come app web”, poi Aggiungi.

DATI E PRIVACY
- L'app salva gli allenamenti in localStorage sul dispositivo/browser. Non c'è backend, account Workout o sincronizzazione cloud.
- Il sito pubblico contiene solo il codice statico dell'app; non caricare mai backup JSON o dati personali nel repository.
- Esporta periodicamente un backup JSON dall'app e conservalo in File/iCloud Drive o in un luogo sicuro. Il backup è manuale.
- HTTPS è fornito automaticamente da GitHub Pages. Il sito è pubblico; i dati degli allenamenti non vengono pubblicati perché restano nel browser dell'iPhone.

FUNZIONI MVP
- Esercizi personalizzabili, serie uguali o ripetizioni diverse per serie.
- Checklist giornaliera delle serie e progressi.
- Totali per esercizio, giornate allenate, streak e grafico ultimi 7 giorni.
- Turni automatici configurabili e modalità manuale con eccezioni per singola data.
- Orario promemoria differenziato per mattina/pomeriggio/notte/riposo.
- Esportazione/importazione backup JSON e tema scuro.

LIMITAZIONI
- Il promemoria attuale viene controllato mentre l'app è aperta; non è una notifica pianificata garantita quando l'app è chiusa.
- Non c'è sincronizzazione tra dispositivi.
- Cancellare i dati del sito o rimuovere i dati di Safari può cancellare i dati locali: conserva i backup.

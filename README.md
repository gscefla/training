# Personal Trainer

Web app per iPhone per creare, modificare e seguire schede di allenamento a corpo libero, con timer guidato e animazioni di ogni esercizio.

È una **PWA** (Progressive Web App): si apre da Safari, si aggiunge alla schermata Home e da lì funziona come un'app vera, a schermo intero e anche **offline**. Non serve l'App Store né un account.

**App online:** https://gscefla.github.io/training/

---

## Installazione su iPhone

1. Apri https://gscefla.github.io/training/ con **Safari** (non Chrome).
2. Tocca **Condividi → Aggiungi alla schermata Home → Aggiungi**.
3. Apri l'app dall'icona **PT**: parte a schermo intero e da quel momento funziona anche senza connessione.

---

## Funzionalità

### Schede e giorni
- **Più schede**: per esempio "Scheda 1" e "Scheda 2", ognuna con i propri giorni.
- Tocca il **nome della scheda** in alto per cambiarla, crearne una nuova, rinominarla, duplicarla (con tutti i giorni) o eliminarla.
- I **giorni** compaiono come pillole sotto il titolo; il **+** in alto aggiunge un giorno alla scheda attuale.
- Dal pulsante **•••** di un giorno puoi rinominarlo, duplicarlo, cambiarne l'ordine, spostarlo in un'altra scheda o eliminarlo.
- Riquadri riepilogativi per ogni giorno: **durata stimata**, **numero di esercizi**, **numero di circuiti**.
- **Carica esempio**: un programma di 3 giorni a corpo libero (core, gambe, busto) da cui partire.

### Esercizi
- **Libreria di 54 esercizi a corpo libero** divisi in Core, Gambe, Spinta, Tirata, Cardio e Mobilità, con ricerca per nome.
- Ogni esercizio si aggiunge con valori di partenza già impostati e si modifica toccandolo.
- Esercizi **a ripetizioni** o **a tempo**, con **serie**, **ripetizioni/secondi**, **recupero** e **note** (es. "ginocchia a terra").
- **Esercizi personalizzati** con nome libero.
- Riordino con le frecce ↑ ↓, eliminazione con **Annulla** per qualche secondo.

### Circuiti
- Raggruppa più esercizi in un **circuito** da ripetere per un certo numero di **giri**, con **recupero tra i giri**.
- Dentro il circuito ogni esercizio ha la sua durata/ripetizioni e una breve **pausa** prima del successivo.
- Un esercizio si può spostare dentro o fuori da un circuito dal campo **Posizione**.
- I circuiti sono evidenziati in **ciano**.

### Animazioni
- Ogni esercizio della libreria ha una **figura stilizzata animata** che mostra il movimento, in stile pittogramma.
- Vista **di profilo** o **frontale** secondo l'esercizio; gli arti sul lato lontano sono più scuri, per capire quale lavora negli esercizi alternati.
- Attrezzi disegnati dove servono: sedia, muro, sbarra, tavolo, gradino.
- Per gli esercizi personalizzati l'animazione viene riconosciuta dal nome, oppure si sceglie dal menu **Animazione**.

### Allenamento guidato
- **Inizia allenamento** apre il player a schermo intero con l'animazione grande e un **anello del tempo**.
- **Preparati**: conto alla rovescia di 5 secondi (anello giallo) all'inizio e prima degli esercizi a tempo non preceduti da un recupero.
- Esercizi a tempo e recuperi **avanzano da soli**; per quelli a ripetizioni si tocca **Fatto ✓**.
- **Bip** negli ultimi 3 secondi e a fine fase.
- Colori per fase: **verde** sforzo, **ciano** recupero (con l'anteprima del prossimo esercizio), **giallo** preparazione.
- Comandi: **Pausa / Riprendi**, **Indietro**, **Salta**, **Termina**; barra di avanzamento e contatore degli esercizi.
- Lo **schermo resta acceso** durante l'allenamento (dove iOS lo consente).

### Dati e backup
- I dati sono salvati **solo sul dispositivo** (memoria del browser): ogni iPhone o browser ha la sua copia, non c'è sincronizzazione.
- Toccando **Backup** in alto: **Esporta backup** (su iPhone si apre la condivisione per salvarlo in File, iCloud Drive o inviarlo) e **Importa backup**. Mostra anche la data dell'ultimo backup.
- L'importazione **aggiunge** schede e giorni a quelli presenti.
- Attenzione: eliminando l'icona dell'app o i dati di Safari i dati si perdono. Fai un backup ogni tanto.

### Stile
- Tema scuro con colori neon (verde lime, ciano, giallo), font di sistema arrotondato, card e finestre che si aprono dal basso come nelle app iOS.
- Icona: monogramma **PT** in corsivo, sfumato lime → ciano su nero.
- La versione e la data dell'app sono in fondo al menu delle schede.

---

## Struttura del repository

| File | Contenuto |
|---|---|
| `index.html` | Tutta l'app: interfaccia, stili, logica, animazioni |
| `manifest.webmanifest` | Nome, icone e impostazioni per l'installazione come app |
| `sw.js` | Service worker: cache per il funzionamento offline |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Icone dell'app |

## Pubblicare un aggiornamento

1. Modifica i file e aggiorna la versione in `index.html` (costante `APP`).
2. In `sw.js` incrementa `VERSIONE` (es. `allenamento-v10` → `allenamento-v11`), così gli iPhone scaricano la nuova versione.
3. Fai commit su `main`: GitHub Pages pubblica in 1–2 minuti.
4. Sull'iPhone apri l'app con internet attivo; se serve chiudila e riaprila.

Se cambia l'icona, va rimossa e riaggiunta alla schermata Home (fare prima un backup).

---

## Versioni

| Versione | Novità |
|---|---|
| 1.10 | Icona + centrata nella libreria esercizi |
| 1.9 | Conto alla rovescia "Preparati" di 5 secondi |
| 1.8 | Avviso "Annulla" centrato su una riga |
| 1.7 | Scorrimento fino in fondo, istruzioni visibili anche senza giorni |
| 1.6 | Nuova icona: monogramma PT lime-ciano |
| 1.5 | Nome "Personal Trainer", versione e data nel menu |
| 1.4 | Finestra Backup dedicata, scritta di salvataggio più chiara |
| 1.3 | Più schede con i propri giorni, "Annulla" visibile 3 secondi |
| 1.0 | Prima versione: giorni, esercizi, circuiti, animazioni, timer, backup |

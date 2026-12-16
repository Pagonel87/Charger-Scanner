# Charger-Scanner · Ricarica vicina

Web app per iPhone che elenca le colonnine pubbliche di ricarica per auto elettriche e indica le meno costose.

## Funzioni

- **Dove cercare:** intorno a te (GPS), intorno a un luogo cercato, oppure **lungo un percorso** verso una destinazione.
- **Ordinamento** per distanza (o ordine lungo il percorso) e per **prezzo effettivo** €/kWh; la più economica è evidenziata e i prezzi hanno un pallino verde/giallo/rosso rispetto alle altre della zona.
- **Profilo auto:** connettori utilizzabili, potenza massima AC e DC, batteria e percentuale di ricarica. Nasconde le prese incompatibili e stima **costo e tempo** di ogni ricarica.
- **Tariffe e abbonamenti:** più piani per operatore (a consumo, abbonamento) con prezzo AC / DC < 100 kW / DC ≥ 100 kW, costo fisso per ricarica e canone mensile ripartito sulle ricariche al mese. L'app sceglie il piano più conveniente. I valori iniziali sono indicativi.
- **Filtri:** AC/DC, velocità (Lenta AC ≤ 7,4 kW · Accelerata AC > 7,4 kW · Rapida DC < 100 kW · Ultra-rapida DC ≥ 100 kW), operatore, potenza minima, numero di prese, solo pubbliche, senza tessera obbligatoria, aperte 24 ore (quando indicato), solo con prezzo noto, solo preferiti. I filtri principali sono anche nella riga di scorciatoie sopra l'elenco.
- **Preferiti** con la stella.
- **Scheda dettaglio** con tutte le prese, prezzo e tempo per ciascuna, tipo di accesso, data dell'ultimo aggiornamento e **segnalazioni degli utenti** di Open Charge Map.
- **Bussola:** frecce che indicano la direzione di ogni colonnina.
- **Trascina in giù per aggiornare**, ultimo elenco salvato mostrato subito all'apertura, funzionamento offline dell'app (service worker).

## Dati e servizi

- Colonnine: [Open Charge Map](https://openchargemap.org) (CC BY 4.0). L'app scarica una volta a settimana l'elenco di operatori e connettori (`/v3/referencedata`) e poi chiede i risultati in formato compatto; tiene i risultati per 5 minuti e li riscarica solo se ti sposti di oltre 1,5 km. Le segnalazioni si scaricano solo aprendo la scheda di una colonnina.
- Ricerca luoghi: [Nominatim / OpenStreetMap](https://nominatim.openstreetmap.org).
- Percorsi: server dimostrativo [OSRM](https://project-osrm.org) (adatto a un uso personale e occasionale).

## Installazione su iPhone

1. Apri l'indirizzo GitHub Pages del repository in **Safari** (serve https perché la posizione funzioni).
2. Tocca **Condividi → Aggiungi alla schermata Home**.
3. Al primo avvio consenti l'accesso alla posizione (e, se usi la bussola, a movimento e orientamento).

## Note

- La chiave API di Open Charge Map è inclusa in `index.html` (`DEFAULT_KEY`); se ne inserisci un'altra nelle impostazioni dell'app, ha la precedenza.
- È una pagina HTML statica, senza build: basta pubblicare i file così come sono.

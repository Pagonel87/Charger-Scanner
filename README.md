# Charger-Scanner · Ricarica vicina

Web app per iPhone che elenca le colonnine pubbliche di ricarica per auto elettriche vicino alla posizione attuale.

- Elenco ordinabile per **distanza** o **prezzo** (€/kWh), con la colonnina più economica evidenziata e la stima del costo di una ricarica.
- Filtri per **operatore/brand**, **tipo di corrente** (AC/DC), **velocità** (Lenta AC ≤ 7,4 kW · Accelerata AC > 7,4 kW · Rapida DC < 100 kW · Ultra-rapida DC ≥ 100 kW), potenza minima e raggio di ricerca.
- Tariffe per operatore modificabili dall'app (pulsante «Tariffe»). I valori iniziali sono indicativi: correggili con quelli del tuo abbonamento.
- Pulsante «Indicazioni» che apre Mappe di Apple.

Dati delle colonnine: [Open Charge Map](https://openchargemap.org) (CC BY 4.0).

## Installazione su iPhone

1. Apri l'indirizzo GitHub Pages del repository in **Safari** (serve https perché la posizione funzioni).
2. Tocca **Condividi → Aggiungi alla schermata Home**.
3. Al primo avvio consenti l'accesso alla posizione.

## Note

- La chiave API di Open Charge Map è inclusa in `index.html` (`DEFAULT_KEY`); se ne inserisci un'altra nelle impostazioni dell'app, ha la precedenza.
- È un'unica pagina HTML statica, senza build: basta pubblicare i file così come sono.

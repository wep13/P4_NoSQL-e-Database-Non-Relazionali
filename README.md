<img width="259" height="101" alt="image" src="https://github.com/user-attachments/assets/85f47684-bad1-42eb-b478-a9edecb2067e" />


> **Project of the Master in AI Development — Module “NoSQL-e-Database-Non-Relazionali”**  
> Student: Michele Assirelli

# Cartelle Cliniche – MongoDB


Progetto MongoDB per la gestione di cartelle cliniche ospedaliere. Lo script costruisce il database, lo popola con dati di esempio e calcola la **degenza media per paziente** tramite l'Aggregation Framework.

## Panoramica

Lo script `progetto_mongodb.js` esegue in sequenza tre operazioni:

1. **Creazione del database** `cartelle_cliniche` e della collection `pazienti`. La collection viene eliminata all'inizio di ogni esecuzione (`drop()`), in modo da garantire uno stato iniziale pulito ed evitare duplicati.
2. **Popolamento** con 5 pazienti fittizi, ciascuno con 2 ricoveri (10 ricoveri in totale).
3. **Calcolo del KPI** di degenza media per paziente tramite pipeline di aggregazione.

## Modello dei dati

Ogni paziente è rappresentato da un singolo documento. I ricoveri sono **embeddati** nell'array `ricoveri` e non gestiti in una collection separata.

**Motivazione della scelta.** I ricoveri sono informazioni strettamente legate al paziente e vengono consultate insieme a esso: l'embedding permette di leggere l'intera storia clinica con una singola query, senza `$lookup` tra collection diverse.

```js
{
  nome: "Mario Rossi",
  ricoveri: [
    {
      data: ISODate("2026-01-10T08:30:00Z"),
      diagnosi: "Polmonite batterica",
      anamnesi: "Paziente con febbre elevata, tosse produttiva e difficoltà respiratorie",
      prognosi: "Favorevole dopo terapia antibiotica e monitoraggio respiratorio.",
      data_dimissione: ISODate("2026-01-18T10:00:00Z")
    }
  ]
}
```

| Campo                        | Tipo     | Descrizione                  |
|------------------------------|----------|------------------------------|
| `nome`                       | `String` | Nome e cognome del paziente  |
| `ricoveri[].data`            | `Date`   | Data di ingresso             |
| `ricoveri[].diagnosi`        | `String` | Diagnosi                     |
| `ricoveri[].anamnesi`        | `String` | Anamnesi                     |
| `ricoveri[].prognosi`        | `String` | Prognosi                     |
| `ricoveri[].data_dimissione` | `Date`   | Data di dimissione           |

## KPI: degenza media per paziente

Il KPI è calcolato con una pipeline di aggregazione in tre stage:

| Stage      | Descrizione                                                                         |
|------------|-------------------------------------------------------------------------------------|
| `$unwind`  | Genera un documento per ogni ricovero (10 documenti)                                |
| `$project` | Calcola il campo `degenza`, ovvero i giorni tra ingresso e dimissione (`$dateDiff`) |
| `$group`   | Raggruppa per paziente e calcola la media con `$avg`                                |

```js
db.pazienti.aggregate([
  { $unwind: "$ricoveri" },
  { $project: {
      nome: 1,
      degenza: {
        $dateDiff: {
          startDate: "$ricoveri.data",
          endDate: "$ricoveri.data_dimissione",
          unit: "day"
        }
      }
  } },
  { $group: {
      _id: "$nome",
      degenza_media_giorni: { $avg: "$degenza" }
  } }
])
```

Impostando `_id: null` nello stage `$group` si ottiene un unico indicatore globale per l'intera struttura.

> **Nota.** Con `unit: "day"`, `$dateDiff` conta i confini di giorno attraversati tra le due date, non intervalli di 24 ore.

### Output atteso

```js
{ _id: "Mario Rossi",      degenza_media_giorni: 5.5 }
{ _id: "Laura Bianchi",    degenza_media_giorni: 6 }
{ _id: "Giuseppe Verdi",   degenza_media_giorni: 17 }
{ _id: "Anna Ferrari",     degenza_media_giorni: 8 }
{ _id: "Francesca Conti",  degenza_media_giorni: 4.5 }
```

L'ordine dei documenti restituiti da `$group` non è garantito.

## Requisiti

- **MongoDB 5.0 o superiore** (l'operatore `$dateDiff` è disponibile da questa versione)
- Uno tra:
  - [MongoDB for VS Code](https://marketplace.visualstudio.com/items?itemName=mongodb.mongodb-vscode) (la sintassi `use("cartelle_cliniche")` è quella dei playground)
  - [`mongosh`](https://www.mongodb.com/docs/mongodb-shell/)

## Utilizzo

**MongoDB for VS Code**

1. Connettersi a un'istanza MongoDB.
2. Aprire `progetto_mongodb.js` come Playground.
3. Eseguire con *Run*.

**mongosh**

```bash
mongosh --file progetto_mongodb.js
```

## Struttura del repository

```text
.
├── progetto_mongodb.js   # creazione database, popolamento e calcolo KPI
└── README.md
```

## Possibili sviluppi

- Validazione dello schema con `$jsonSchema`
- Indice su `nome` per le ricerche per paziente
- KPI aggiuntivi: numero di ricoveri per paziente, diagnosi più frequenti, degenza media per diagnosi

## Note sui dati

Tutti i dati (pazienti, diagnosi, date) sono **fittizi** e utilizzati esclusivamente a scopo didattico.
.
├── progetto_mongodb.js   # creazione DB, inserimento dati e KPI
└── README.md
```

## ⚠️ Nota

Tutti i dati presenti (pazienti, diagnosi, date) sono **fittizi** e creati a solo scopo didattico.

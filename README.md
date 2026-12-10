# P3_NoSQL-e-Database-Non-Relazionali


# 🏥 Cartelle Cliniche – MongoDB

Piccolo progetto MongoDB che modella le **cartelle cliniche di un ospedale** e calcola un KPI con l'**Aggregation Framework**: la **degenza media in giorni per paziente**.

Lo script crea il database, inserisce cinque pazienti fittizi con i relativi ricoveri e, infine, esegue una pipeline di aggregazione per ottenere il KPI.

## 📌 Cosa fa lo script

1. **Creazione del database** `cartelle_cliniche` e della collection `pazienti` (con `drop()` iniziale, così ogni esecuzione parte da uno stato pulito e non crea duplicati).
2. **Inserimento di 5 pazienti fittizi**, ognuno con 2 ricoveri (10 ricoveri in totale).
3. **Calcolo del KPI**: durata media del ricovero (in giorni) per ogni paziente.

## 🗂️ Modello dei dati

I ricoveri sono **embeddati** nel documento del paziente (array `ricoveri`), anziché essere in una collection separata. Motivazione: sono informazioni strettamente legate al paziente e vengono consultate insieme a lui, quindi non servono join (`$lookup`) tra collection diverse.

```js
{
  nome: "Mario Rossi",
  ricoveri: [
    {
      data: ISODate("2026-01-10T08:30:00Z"),            // data di ingresso
      diagnosi: "Polmonite batterica",
      anamnesi: "Paziente con febbre elevata, tosse produttiva e difficoltà respiratorie",
      prognosi: "Favorevole dopo terapia antibiotica e monitoraggio respiratorio.",
      data_dimissione: ISODate("2026-01-18T10:00:00Z")
    },
    // ...
  ]
}
```

| Campo             | Tipo     | Descrizione                          |
|-------------------|----------|--------------------------------------|
| `nome`            | `String` | Nome e cognome del paziente          |
| `ricoveri[].data` | `Date`   | Data di ingresso in ospedale         |
| `ricoveri[].diagnosi` | `String` | Diagnosi del ricovero            |
| `ricoveri[].anamnesi` | `String` | Anamnesi del paziente            |
| `ricoveri[].prognosi` | `String` | Prognosi                         |
| `ricoveri[].data_dimissione` | `Date` | Data di dimissione        |

## 📊 KPI: degenza media per paziente

La pipeline di aggregazione è composta da tre stage:

| Stage      | Funzione                                                                                           |
|------------|----------------------------------------------------------------------------------------------------|
| `$unwind`  | Genera un documento per ogni ricovero di ogni paziente (10 documenti)                              |
| `$project` | Calcola il campo `degenza` (giorni tra ingresso e dimissione) con `$dateDiff`                      |
| `$group`   | Raggruppa per paziente e calcola la media con `$avg`                                               |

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

> 💡 Con `_id: null` nello stage `$group` si ottiene invece un **unico indicatore globale** per tutto l'ospedale.

### Risultato atteso

```js
{ _id: "Mario Rossi",      degenza_media_giorni: 5.5 }
{ _id: "Laura Bianchi",    degenza_media_giorni: 6 }
{ _id: "Giuseppe Verdi",   degenza_media_giorni: 17 }
{ _id: "Anna Ferrari",     degenza_media_giorni: 8 }
{ _id: "Francesca Conti",  degenza_media_giorni: 4.5 }
```

*(L'ordine dei documenti restituiti da `$group` non è garantito.)*

## ▶️ Come eseguirlo

### Requisiti

- **MongoDB 5.0+** (l'operatore `$dateDiff` è disponibile da questa versione)
- Una delle seguenti opzioni:
  - [MongoDB for VS Code](https://marketplace.visualstudio.com/items?itemName=mongodb.mongodb-vscode) (consigliato: la sintassi `use("cartelle_cliniche")` è quella dei *playground*)
  - `mongosh`

### Esecuzione

**Con VS Code**: apri il file `.js` come MongoDB Playground e premi *Run*.

**Con mongosh**:

```bash
mongosh --file progetto_mongodb.js
```

## 📁 Struttura del repository

```text
.
├── progetto_mongodb.js   # creazione DB, inserimento dati e KPI
└── README.md
```

## ⚠️ Nota

Tutti i dati presenti (pazienti, diagnosi, date) sono **fittizi** e creati a solo scopo didattico.

# DATA-MODEL.md — Summer Road Trip FR 2026 (Planner)

Documento di sola analisi, nessun file modificato. Riferimenti a `index.html` (righe) e a `progetto-sud-francia.json` (export reale di `state`).

---

## 1. Oggetto `state` globale

Definito/inizializzato di default alla riga 508:

```js
let state = {
  v: 6,                 // versione schema dati, usata dalla migrazione (normalize/migStop/migRoute)
  stops: [],             // array di "stop" (luoghi), vedi §2
  routes: [],             // array di "route" (percorsi), vedi §3
  activeRouteId: null,    // id dell'ultimo percorso "attivo" (selezionato/usato in operazioni tipo nuovo percorso)
  expandedRouteId: null,  // id del percorso attualmente espanso/aperto nel pannello Percorsi e sulla mappa
  people: 5,              // numero persone per calcolo budget pro-capite
  panelw: 420,            // larghezza pannello (usata da setupResizer, vedi RISKS: elemento resizer assente)
  collapsed: {},           // mappa id-card -> bool (vestigiale, non più letta per il rendering, vedi RISKS)
  combined: false,         // vista mappa combinata (tutti i percorsi vs. solo quello espanso)
  fuel: { cons: 7, price: 1.85 },  // consumo L/100km e prezzo €/L per calcolo budget carburante
  team: [],                // array di persone per inventario, vedi §4
  items: [],               // array di oggetti inventario, vedi §5
  baseMap: "Voyager",      // tile layer di base selezionato ("Voyager"|"Topografica"|"Standard"|"Satellite")
  theme: "light",          // tema chiaro/scuro ("light"|"dark")
  heatR: 16,               // raggio heatmap densità luoghi
  win: null                // geometria finestra drawer flottante {x,y,w,h} (null = agganciata di default)
}
```

Punti di inizializzazione/normalizzazione:
- Default iniziale a riga 508 (usato solo se non c'è nulla in `localStorage` né nell'URL hash).
- `normalize(d)` (riga 1046) è la funzione che, dato un oggetto grezzo caricato da file/localStorage/hash, riempie ogni proprietà mancante con un default (stesso identico set di default della riga 508) e applica le migrazioni su `stops`/`routes` (vedi §6).
- `loadLocal()` (1048) chiama `normalize(JSON.parse(raw))` sul contenuto di `localStorage`.
- `boot()` (1114) tenta prima di caricare da `location.hash` (link condiviso, tramite `decodeState`), altrimenti chiama `loadLocal()`; poi forza comunque `ensureRoute()` e `applyTheme()`.

Variabili di modulo correlate ma **non persistite in `state`** (vivono solo in memoria, si perdono al reload):
- `computed = {}` (509): cache per-route `{ [routeId]: { legs, geom, roads, estimated? } }`, calcolata da `computeRoute()`.
- `editingId`, `formTags`, `formRating`, `formPhotos` (509): stato transiente del form aggiungi/modifica luogo.
- `ui = { search, filterTag, sortBy, view, dock, selectedStopId, heat, calY, calM, calDay, invView?, catSearch? }` (510, più proprietà aggiunte dinamicamente altrove come `ui.invView` riga 692 e `ui.catSearch` riga 741): stato di navigazione/filtri dell'interfaccia, non salvato.
- `undoStack` (511): array di stringhe JSON (snapshot completi di `state`), max 40 elementi (riga 522).

---

## 2. Forma di uno "stop" (luogo/tappa)

Prodotta da `readForm()` (riga 1029) quando si salva dal form, e normalizzata da `migStop()` (riga 1043):

```js
{
  id: "s4piuuw",            // stringa alfanumerica generata da uid() (Math.random in base36)
  name: "Crocodile Farm",
  lat: 44.356895,
  lng: 4.704542,
  tags: ["Animali"],         // array di stringhe, valori ammessi = prima colonna di TYPES (riga 492-500)
  effort: 1,                 // 1-5, indice in EFFORT (riga 502)
  rating: 3,                 // 0-5 stelle
  arrival: "",               // data ISO "YYYY-MM-DD" o ""
  departure: "",             // data ISO o ""
  hours: 3,                  // ore ideali di visita, number o "" 
  orario: "",                // orario HH:MM del giorno (usato nello scadenzario calendario)
  costs: { food: 0, culture: 0, other: 19 },  // numeri, in euro
  desc: "Riserva tropicale con centinaia di coccodrilli...",
  photos: ["https://...jpg", "data:image/jpeg;base64,..."],  // URL esterni o dataURL locali (da upload+resize)
  links: []                  // array di URL stringa
}
```

Note sul campo `photos`: può contenere sia URL remoti sia stringhe `data:` (immagini caricate da file e ridimensionate client-side via `resizeImage()`, riga 1024, poi salvate come base64 dentro lo stato/JSON — vedi RISKS per il rischio di crescita del payload).

---

## 3. Forma di una "route" (percorso)

```js
{
  id: "lado51n",
  name: "Percorso 1",
  stopIds: ["iuraufd", "xmzk4yy", "s4piuuw", "q2mn70d"],  // array ordinato di id di stop, definisce l'ordine di visita
  opts: { avoidMotorway: false, avoidToll: true },
  notes: ""
}
```

Non contiene la geometria calcolata: quella vive separatamente in `computed[route.id]` (in memoria, non persistita):
```js
computed[routeId] = {
  legs: [{ distance: <m>, duration: <s>, estimated?: true }, ...],  // una per tratta tra tappe consecutive
  geom: [[lat,lng], ...],       // polilinea del percorso (da OSRM o, in fallback, punti diretti tra le tappe)
  roads: [{ name, distance }],  // segmenti stradali con nome, da extractRoads()
  estimated?: true              // presente se OSRM non raggiungibile e si è usata la stima haversine
}
```

---

## 4. Persona del team (inventario)

```js
{ id: "xyz123", name: "Marco" }
```
Array `state.team`. `personColor(i)` (riga 675) assegna un colore per indice posizione nell'array (non persistito come proprietà della persona, quindi il colore di una persona può cambiare se l'ordine dell'array cambia — vedi RISKS).

## 5. Oggetto inventario ("item")

```js
{
  id: "abc987",
  name: "Tenda",
  cat: "Campeggio",      // una delle INV_CATS (riga 670)
  owner: "comune",        // "comune" oppure id di una persona in state.team
  qty: 1,
  weight: 3200,           // grammi, unitario (moltiplicato per qty in itemWeight())
  status: "da"            // "da" | "preso" | "valigia" (ciclo definito da STNEXT, riga 678)
}
```
Array `state.items`. Creato da `window.invAdd` (710, manuale), da `addCatItem` (736, dal catalogo `INV_CATALOG` righe 715-724) o dai preset `INV_PRESETS` (righe 725-732, tramite `invPreset` riga 738).

## 6. Altre entità rilevanti

- **Giorno calendario**: non è un'entità propria salvata — è derivato al volo da `dockCalendar()` (951) raggruppando gli `state.stops` per il campo `arrival` (`byDate[s.arrival]`). Non esiste uno "state.days" persistito.
- **Budget**: non è un'entità salvata a parte; è calcolato on-the-fly da `routeTotals(r)` (riga 651) sommando i campi `costs` di tutte le tappe di un percorso più il carburante calcolato da `state.fuel` e la distanza calcolata (`km/100 * cons * price`).
- **Finestra drawer (`state.win`)**: `{ x, y, w, h }` in pixel assoluti, salvata solo se l'utente sposta/ridimensiona il drawer su desktop (`setupDrawerWindow`, riga 829-844).

---

## 7. Chiavi localStorage usate

Ricerca esaustiva di `localStorage.getItem`/`setItem` nel file (righe 1040, 1048):

| Chiave | Uso | Riga |
|---|---|---|
| `sudfrancia-planner-v3` (costante `LS_KEY`, riga 1039) | Chiave di **scrittura** corrente: `persist()` (1040) scrive qui l'intero `state` serializzato JSON ad ogni mutazione | 1040 |
| `sudfrancia-planner-v3` | Prima chiave tentata in **lettura** da `loadLocal()` | 1048 |
| `sudfrancia-planner-v2` | Fallback di lettura legacy se la v3 non esiste | 1048 |
| `sudfrancia-planner-v1` | Secondo fallback di lettura legacy | 1048 |

Non c'è mai una scrittura sulle chiavi `-v1`/`-v2`: sono lette solo per compatibilità con dati di versioni precedenti dell'app, poi tutto viene "promosso" (tramite `normalize`) e risalvato in `-v3` alla prossima `persist()`. Nessuna delle tre chiavi legacy viene mai cancellata esplicitamente con `removeItem` (nessuna occorrenza di `removeItem` in tutto il file).

---

## 8. Funzioni di migrazione/normalizzazione dati

Tutte concentrate nel blocco "persistenza/migrazione" (righe 1038-1048):

- **`migStop(s)`** (riga 1043): normalizza un singolo stop.
  - Genera `id` se assente (`uid()`).
  - Converte il vecchio campo singolare `s.type` (stringa) in `s.tags` (array), se `tags` non esiste già.
  - Applica `TAG_SPLIT` (riga 1042) per **spezzare tag compositi legacy** in più tag singoli: `"Gola / Fiume" → ["Gola","Fiume"]`, `"Montagna / Escursione" → ["Montagna","Escursione"]`, `"Grotta / Insolito" → ["Grotta","Insolito"]` (questi erano probabilmente valori dell'enum `TYPES` in una versione precedente, poi scissi in categorie più granulari).
  - Default: `rating` → 0 se null, `links`/`photos` → `[]` se assenti, `orario` → "" se null.
  - Converte il vecchio campo singolo `s.cost` (numero) nel nuovo oggetto `s.costs = {food:0, culture:0, other: <vecchio valore>}` se `costs` non esiste.
  - Elimina esplicitamente i campi legacy `cost` e `type` con `delete`.

- **`migRoute(r)`** (riga 1044): assicura `r.opts` (default `{avoidMotorway:false, avoidToll:false}`), `r.stopIds` (default `[]`), `r.notes` (default `""`).

- **`fixActive(d)`** (riga 1045): dopo la migrazione, verifica che `activeRouteId` punti a un percorso realmente esistente (altrimenti lo imposta al primo percorso disponibile) e che `expandedRouteId`, se impostato, punti a un percorso esistente (altrimenti lo azzera). Protegge da riferimenti a id di percorsi cancellati.

- **`normalize(d)`** (riga 1046): funzione principale, chiamata da `loadLocal()`, `openFile()`, `pasteCode()`/`decodeState()`. Due percorsi:
  1. **Formato corrente** (l'oggetto ha già `d.routes`): riempie tutti i default mancanti elencati in §1, applica `migStop` a ogni stop e `migRoute` a ogni route, forza `d.v = 6`, chiama `fixActive`.
  2. **Formato vecchissimo** (l'oggetto non ha `d.routes`, presumibilmente solo `d.stops` con eventuale `d.opts` a livello globale): migra gli stop, poi **costruisce un unico percorso sintetico** "Percorso 1" contenente tutti gli stop nell'ordine in cui compaiono, e restituisce un oggetto `state` completo v6.
  - Se `d` è null/undefined, ritorna `null` (i chiamanti verificano questo caso per capire se il parsing/caricamento è fallito).

- **`ensureRoute()`** (riga 1047): se dopo la normalizzazione `state.routes` è ancora vuoto, ne crea uno vuoto di default. Chiamata da `boot()`, `pasteCode()`, `openFile()`.

Versione dati attuale: **v6** (`state.v = 6`, forzato da `normalize`). Non risultano nel codice migrazioni per versioni precedenti a v6 diverse da quelle sopra descritte (non c'è uno switch su `d.v` con casi 1/2/3/4/5 — la migrazione è strutturale/basata su presenza di campi, non versionata a step incrementali).

---

## 9. Confronto con `progetto-sud-francia.json`

File da 2 761 204 byte, **contenuto su una riga sola** (nessun pretty-print), struttura JSON che **corrisponde esattamente** all'oggetto `state` descritto in §1: root con chiavi `v`, `stops`, `routes`, `activeRouteId`, `fuel`, ecc.

Osservazioni concrete dal contenuto:
- `"v":6` — coerente con lo schema corrente.
- Il primo stop (`s4piuuw`, "Crocodile Farm") ha esattamente i campi previsti: `id,name,lat,lng,tags,effort,rating,arrival,departure,hours,desc,photos,links,costs`.
- Il campo `photos` del terzo stop (`iuraufd`, "Le Sentier des Ocres") contiene **sia** un URL remoto **sia** una stringa `data:image/jpeg;base64,...` lunga svariati KB — questo conferma che il progetto reale dell'utente contiene già foto caricate localmente e incorporate come base64, il che spiega la dimensione complessiva di 2.7 MB del file (vedi RISKS.md per l'impatto sul quota di `localStorage`/lunghezza del "codice" di condivisione).
- `"routes":[{"id":"lado51n","name":"Percorso 1","stopIds":[...4 id...],"opts":{"avoidMotorway":false,"avoidToll":true},"notes":""}]` — struttura route conforme.
- `"activeRouteId":"bqrb67r"` presente; `"fuel":{"cons":7,"price":1.85}` corrisponde al default.
- Non risultano (nella ricerca mirata) valori popolati per `team`/`items`/`theme`/`baseMap` con contenuto diverso dal default in questo export — compatibile con un utente che non ha ancora usato l'inventario o cambiato mappa/tema al momento del salvataggio, oppure con un export prodotto da una versione dell'app antecedente all'introduzione di quei campi (in tal caso `normalize()` li aggiungerebbe al primo caricamento).

In sintesi: il file JSON è un vero export prodotto da `saveFile()` (riga 1061, `JSON.stringify(state)` senza indentazione) e rispecchia fedelmente il modello dati corrente; nessuna discrepanza strutturale rilevata.

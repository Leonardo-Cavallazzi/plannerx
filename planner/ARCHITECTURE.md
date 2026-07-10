# ARCHITECTURE.md — Summer Road Trip FR 2026 (Planner)

Documento di sola analisi. Nessun file esistente è stato modificato. File analizzato: `index.html` (1182 righe, ~156 KB), più `sw.js` (25 righe) e `progetto-sud-francia.json` (export dati, riga singola, ~2.7 MB).

Struttura generale del file: `<head>` (righe 1-12) → `<style>` unico inline (righe 13-355) → `<body>` con markup (righe 357-486) → script esterni Leaflet (righe 487-488) → `<script>` unico con tutta la logica applicativa (righe 489-1179).

---

## 1. Struttura del CSS inline (righe 13-355)

Tutto il CSS vive in un solo blocco `<style>` (riga 13 apertura, riga 355 chiusura). Non ci sono fogli di stile esterni propri (solo `leaflet.css` da CDN, riga 10, e i font Google, righe 11-12).

| Sezione | Righe | Contenuto |
|---|---|---|
| Variabili tema chiaro (`:root`) | 14-21 | palette colori, gradienti, glass, shadow, radius, font |
| Variabili tema scuro (`:root[data-theme="dark"]`) | 22-28 | stessa lista di custom property, valori scuri |
| Reset globale + transizioni tema | 29-32 | `*{box-sizing}`, `body,.card,.dockpanel,.btn,#panel{transition:...}`, `prefers-reduced-motion` |
| Header | 33-44 | `header`, `.brandmark`, `.brandtext`, filigrana `header::after` |
| Bottoni `.btn` (varianti primary/sea/line/danger/mini/on) | 45-59 | stile bottone base e varianti, `.iconbtn` |
| Layout `main`/`#panel`/`#mapwrap`/`#map` | 61-65 | contenitore mappa assoluto, pannello scrollabile, `#resizer{display:none}` (riga 64, vedi RISKS) |
| Componente `.card` (header collassabile, accenti colore) | 67-74 | `.card`, `.card>.h`, `.card.collapsed` (vedi RISKS — dead), `.rz` (pannelli ridimensionabili) |
| Combined bar / legenda percorsi | 76-77 | `.combined-bar`, `.legend`, `.legchip` |
| Percorso `.route` e tappe `.stop` | 79-103 | header route, dettaglio espanso, opzioni evita autostrada/pedaggi, righe tappa, marker indice `.idx`, thumbnail `.thumb`, tag, meta, link, azioni, tratta `.leg`, intestazione giorno `.dayhdr` |
| Filtri e statistiche tag / lista luoghi | 105-110 | `.filters`, `.tagstats`, `.tstat`, `ul.places`, `.place`, `.chkbox` |
| Form nuovo/modifica luogo | 112-122 | label, row, input/select/textarea, chips tag, star picker, coordinate, righe link dinamiche, foto |
| Budget di gruppo | 124-128 | `.budget .row2`, griglia celle `.bgrid`/`.bcell`, versione app `.ver` |
| Dock laterale (stile "vecchio", v-precedente) | 130-145 | `#dock`, `.dockrail`, `.dockpanel` — nota: questi selettori sembrano riferirsi a un sistema di dock a icone laterale precedente al drawer attuale (righe 274+), vedi RISKS per possibile codice CSS morto |
| Calendario | 146-151 | `.calmonth`, `.calgrid`, `.cald` (cella giorno), `.callist` |
| Meteo e altimetria (contenitori) | 152-153 | `.wx`, `svg.elev` |
| Modali generiche, toast, lightbox galleria | 155-163 | `.modal`, `.toast`, `.lightbox`, `.galnav`, `.galcount` |
| Marker mappa Leaflet custom (`.mk`) | 165-189 | `.mk-dot`, `.mk-emoji`, `.mk-badge`, bandierina campeggio `.mk-flag`, stato selezionato `.mk-sel`, hero foto tappa nel dock (`.hero`, `.hero .gnav`, `.statgrid`), tooltip mappa `.leaflet-tooltip.map-tip`, pallino GPS `.gpsdot` |
| Rifiniture dock/rail (icone SVG, calendario nav) | 191-201 | piccoli fix inline per SVG dentro bottoni, `.calnav`, `.calquick`, `.dayitem` |
| "Firma editoriale" — override di stile sopra le regole precedenti | 202-213 | ridefinisce `.card>.h`, `.idx`, `.route .ricon`, `.leg::before`, `.dayhdr`, `.tag`, `.dockpanel .dh`, `.ver` con un look più decorativo (righe stitching, pallini). Molte di queste regole duplicano/sovrascrivono selettori già definiti sopra (vedi RISKS) |
| Tooltip marker con etichetta permanente, controllo layer Leaflet, legenda percorso combinato | 214-221 | `.leaflet-tooltip.mk-label`, `.leaflet-control-layers`, `.legrow` |
| Tooltip altimetria interattivo | 222-223 | `.elevwrap`, `.elvtip` |
| Inventario di viaggio | 224-244 | `.team`, `.person`, form aggiunta `.invadd`, toggle vista `.invview`, gruppi `.invgroup`, riga oggetto `.invitem` con stato (`.st-da/.st-preso/.st-valigia`), totale `.invtot` |
| Selettore mappa base personalizzato (Leaflet control) | 246-252 | `.mapsel`, `.mapsel-btn`, `.mapsel-menu`, `.mapsel-opt` |
| Modale catalogo oggetti inventario | 253-260 | `.catgrp`, `.catgh`, `.catrow`, `.invtools`, `.preset-row`, `.manadd` |
| Ritocchi glossy tag/chip | 261-263 | ombre inset ripetute su `.tag`/`.tstat` (duplica/estende regole di riga 95 e 108, vedi RISKS) |
| Menu azioni compatto per riga (dettagli `<details>`) | 264-270 | `.rowmenu`, `.rowmenu>summary`, `.rowmenu .menu` |
| Barra comandi mobile (nascosta su desktop) | 271-272 | `#mobilebar{display:none}` |
| **v11 "fusion": rail di comando + drawer flottante** | 274-318 | `#railbar` (icone laterali sinistra), `.rail-btn`, `#drawer` (finestra flottante ridimensionabile/trascinabile), `#drawerHead`, maniglie di resize `.rzh.*`, `#verbar` (etichetta versione), `#heatCtrl` (slider raggio heatmap), sistema "una card visibile alla volta" `#panel > .card.active`, tab secondarie `.subtabs`, skeleton shimmer `.skel` |
| **v12 "vitalità": animazioni** | 320-337 | keyframes `mkPop` (comparsa marker), `fadeUp` (contenuto card), `railPulse` (pulsazione bottoni heat/gps attivi), `slideIn` (sottolineatura tab), `sweep` (luce sui bottoni primary), `glowIn` (marker selezionato) |
| Media query mobile (`max-width:860px`) | 339-354 | nasconde `#railbar`, il drawer diventa bottom-sheet a tutta larghezza, compare `#mobilebar` |

Osservazione strutturale: il CSS mostra chiaramente **due generazioni sovrapposte di UI**: un vecchio impianto a card impilate/collassabili con dock laterale a pannelli (righe 67-145, "vecchio dock") e la revisione "v11 fusion" con rail-icone + drawer flottante + vista a singola card attiva (righe 274-318), poi rifinita da "v12" (righe 320-337). Le regole vecchie non sono state rimosse — vedi RISKS.md.

---

## 2. Blocchi JS principali (righe 489-1179, dentro `<script>`)

| Blocco | Righe | Ruolo |
|---|---|---|
| Costanti globali (versione, tipi di luogo, colori percorso, codici meteo) | 491-506 | `APP_VERSION`, `TYPES` (22 categorie con emoji/colori), `typeMeta`, `EFFORT`, `primaryTag`, `ROUTE_COLORS`, `routeColor`, `WCODE` |
| Stato globale e variabili di modulo | 508-511 | `state`, `computed` (cache calcoli percorso), `editingId`, `formTags`, `formRating`, `formPhotos`, `ui` (stato UI transiente), `undoStack`, riferimenti Leaflet (`map`, `markersLayer`, `routeLayer`, `heatLayer`, `gpsMarker`, `gpsWatch`, `deferredInstall`) |
| Helper generici | 513-523 | `$`, `uid`, `byId`, `expandedRoute`, `getComp`, `getLegs`, `invalidate`, `stopCost`, `snapshot`/`undo` (undo stack via serializzazione JSON dello stato) |
| **Setup mappa Leaflet e marker** | 525-596 | `initMap` (crea mappa, 4 tile layer, controllo mappa base custom), `updateZoomClass`, `buildMapCtrl` (UI selettore mappa), `cssUrl`, `stopMarker` (icona divIcon per tappa), `swapPhoto` (fallback se foto non carica), `refreshMap` (ridisegna marker+percorso+heatmap), `fitToExpanded`, `selectStop` |
| **Routing (OSRM) e ottimizzazione** | 598-648 | `computeRoute` (fetch OSRM, fallback stima haversine), `extractRoads`/`mainRoads` (nomi strade principali), `calcRoute`/`calcAll`, `haversine`, `optimizeOrder` (nearest-neighbour + 2-opt), `openInGMaps`, `exportGPX`, `mergeAll` |
| **Totali/Budget** | 650-668 | `routeTotals`, `nights`, `fmtDur`/`fmtKm`, `renderBudget` (persone, consumo/prezzo carburante) |
| **Inventario/bagagli** | 669-746 | costanti `INV_CATS`, `INV_WEIGHTS`, `CAT_DEFAULT`, `PERSON_COLORS`, `guessWeight`, `personColor`/`personName`, `STLABEL`/`STNEXT` (ciclo stato oggetto), `itemWeight`, `renderInventory`, funzioni globali `window.inv*` (add/del/cycle/set persona e oggetti), catalogo `INV_CATALOG` (righe 715-724) e preset `INV_PRESETS` (725-732), `catWeight`/`catCat`/`hasItem`/`addCatItem`/`removeByName`, `renderCatalog` |
| Vista combinata percorsi (legenda multi-percorso) | 750-769 | `renderCombinedBar` |
| **Render percorsi** | 771-797 | `renderRoutes` (lista percorsi + dettaglio espanso), `wireDrag` (drag&drop riordino tappe dentro un percorso), `toggleRoute`, `stopRow` (markup singola tappa in lista) |
| Helper markup condivisi tappa | 798-801 | `tagRow`, `starHtml`, `metaBits`, `linkRow` |
| **Render luoghi (tutti i punti, ricerca/filtro/ordinamento)** | 803-815 | `renderTagStats`, `renderPlaces` |
| **Sistema Dock/Drawer (pannello di dettaglio mobile/desktop)** | 817-904 | `drawerTitleText`, `dockedGeom`/`applyWinGeometry`/`setupDrawerWindow` (drawer flottante trascinabile/ridimensionabile), `openView`/`closeDrawer` (gestione vista attiva a card singola), `syncSubtabs`, `openDock`/`closeDock`, `renderDock` (dispatcher: mappa `stop→dockStop`, `trip→dockTrip`, `cal→dockCalPlus`), `dockSummary`, `dockStop` (scheda tappa con hero foto, stat grid, link, azioni), `dockRoads`/`dockElev`/`dockWeather` (funzioni "vecchie", non più raggiunte da `renderDock`, vedi RISKS), `dockTrip` (riepilogo percorso + strade + call-to-action altimetria), `dockCalPlus` (meteo tappa + calendario) |
| **Meteo (Open-Meteo)** | 906-921 | `loadWeather`: meteo attuale + clima medio mensile su 5 anni storici |
| **Altimetria (Open-Meteo elevation)** | 923-948 | `loadElevation`: campiona il tracciato, disegna profilo SVG interattivo con tooltip al passaggio del mouse |
| **Calendario dock (drag&drop giorno)** | 950-980 | `dockCalendar` (griglia mese), `window.calNav/calToday/calTrip/setOrario/unsetDay/addToDay`, `dockCalendar.post` (binding eventi post-render: click giorno, drop luogo trascinato) |
| **GPS live** | 981-991 | `toggleGps` (watchPosition, marker `.gpsdot`, tappa più vicina) |
| **Azioni app (namespace globale `app`)** | 993-1004 | `app.select/edit/dup/del/move/toggleInclude/fly`, esposte su `window.app` insieme ad altre funzioni globali usate negli `onclick` inline del markup generato |
| Galleria lightbox foto | 1006-1010 | `openGallery`, `showGalleryImg`, `galMove` |
| Collassabili (vestigiale) | 1012-1014 | `expandCard`, `setupCollapsibles` — vedi RISKS |
| **Form aggiungi/modifica luogo** | 1016-1032 | `buildTagChips`/`syncTagChips`, `buildStars`/`syncStars`, `buildTypeFilter`, `renderPhotoPreview`, `addPhotoUrl`, `resizeImage` (ridimensiona lato client via canvas, converte in dataURL JPEG), `addPhotoFiles`, gestione righe link dinamiche (`rowInput`/`collectRows`/`setRows`), `readForm`/`fillForm`/`clearForm`/`saveStop` |
| **Geocoding e descrizione automatica** | 1034-1036 | `geocode` (Nominatim), `autoDesc` (Wikipedia IT extract) |
| **Persistenza e migrazione dati** | 1038-1048 | `LS_KEY`, `persist`/`persistSoon` (debounce 500 ms), `TAG_SPLIT` (mappa vecchi tag compositi → nuovi tag multipli), `migStop`/`migRoute`/`fixActive`/`normalize` (funzione principale di migrazione, gestisce sia formato "vecchio" senza `routes` sia formato corrente), `ensureRoute`, `loadLocal` (legge chiave corrente o due chiavi legacy) |
| **Condivisione tramite codice/link compresso** | 1050-1058 | `gzip`/`gunzip` (CompressionStream/DecompressionStream API), `b64u`/`unb64u` (base64 URL-safe), `encodeState`/`decodeState`, `openShare`, `pasteCode` |
| **Import/export file** | 1060-1064 | `saveFile` (scarica JSON, nome fisso `progetto-sud-francia.json`), `openFile`, `bulkAdd` (import in blocco `nome;lat;lng`), `exportCSV` |
| **Libretto di viaggio PDF (stampa)** | 1066-1094 | `booklet` — genera un documento HTML in una nuova finestra e chiama `window.print()` dopo 600 ms |
| Resizer pannello (vestigiale) | 1096-1097 | `setupResizer` — vedi RISKS (elemento `#resizer` non esiste nel markup) |
| **Utility varie** | 1099-1109 | `css` (legge custom property calcolata), `parseCoord`, `shortUrl`, `fmtDate`, `download`, `escapeHtml`/`escapeAttr`/`xml`, `closeModals`, `toast` |
| **Render orchestrator** | 1111 | `renderAll` — chiama in sequenza `renderCombinedBar`, `renderRoutes`, `renderTagStats`, `renderPlaces`, `renderBudget`, `renderInventory`, `refreshMap`, e se un dock è aperto `renderDock` |
| **Bootstrap applicazione** | 1113-1179 | `applyTheme`, `boot` (async, chiamata su `DOMContentLoaded` riga 1179): inizializza UI statica, carica stato da hash URL condiviso o da localStorage, normalizza, disegna tutto, e registra ~50 event listener su bottoni/form/modali/drawer/tastiera, infine registra il service worker (riga 1177) |

### 2.1 Funzioni chiave e relazioni principali

- `boot()` (1114) è il punto di ingresso: chiama `initMap()`, `loadLocal()`/`decodeState()`, `normalize()`, `renderAll()`, poi registra gli event listener.
- `renderAll()` (1111) è il fulcro del rendering: viene richiamata da **quasi ogni** handler che muta lo stato (creazione/modifica/eliminazione tappe, percorsi, drag&drop, toggle vista combinata, undo, apertura file/codice condiviso).
- `persist()`/`persistSoon()` (1040-1041) sono chiamate subito dopo quasi ogni mutazione di `state`, scrivendo l'intero oggetto `state` serializzato in `localStorage` (nessun debounce su `persist()` diretto, solo su `persistSoon()` usato per input testuali/slider ad alta frequenza).
- `snapshot()` (522) viene chiamata prima delle mutazioni "distruttive" (elimina, ottimizza ordine, incolla codice, apri file) per abilitare `undo()` (523), che ripristina lo stato da `undoStack` (array di stringhe JSON, max 40 voci).
- `computeRoute()` (599) e la cache `computed` (509) disaccoppiano il calcolo OSRM (costoso, di rete) dal rendering: `getLegs`/`getComp` (517-518) leggono da `computed`, mai da `state` direttamente per le metriche di percorso.
- `renderDock()` (860) è un piccolo dispatcher a tabella (`map0`) che sceglie quale funzione generatrice di HTML chiamare (`dockStop`, `dockTrip`, `dockCalPlus`) in base a `ui.dock`.

---

## 3. Flusso dati: state → render → mappa

1. **Stato**: un unico oggetto globale `state` (riga 508) contiene tutti i dati persistiti (tappe, percorsi, persone, inventario, impostazioni). Un secondo oggetto `computed` (riga 509) contiene dati derivati non persistiti (geometria percorso OSRM, tratte, strade) — invalidato esplicitamente da `invalidate(rid)` (519) ogni volta che cambia l'ordine o le opzioni di un percorso.
2. **Mutazione**: gli handler DOM (bottoni, form, drag&drop) mutano direttamente le proprietà di `state`/`computed`, quasi sempre preceduti da `snapshot()` e seguiti da `persist()`/`persistSoon()` e da `renderAll()` o dal singolo `render*()` necessario (es. `renderInventory()` dopo un'azione inventario, senza richiamare `renderAll()` intero).
3. **Render pannelli**: ogni area (percorsi, luoghi, budget, inventario, dock) ha una propria funzione `render*` che rigenera l'HTML via `innerHTML` a partire da `state`/`computed`/`ui`, poi ri-allega gli event listener sugli elementi appena creati (pattern "distruggi e ricrea", niente diffing).
4. **Sincronizzazione con la mappa**: `refreshMap()` (575) è l'unico punto che ridisegna i marker Leaflet: svuota `markersLayer`/`routeLayer` e li ripopola da `state.stops`/`state.routes`/`computed`. Viene invocata da `renderAll()` e da singoli handler mappa-specifici (toggle heatmap, cambio raggio heatmap, GPS). Non c'è binding reattivo: ogni chiamata è un ridisegno completo dei layer.
5. **UI transiente** (`ui`, riga 510: vista corrente, filtro ricerca, tab dock aperta, giorno calendario selezionato, stato heatmap) non è persistita in `localStorage` (a differenza di `state`) — si perde al refresh, eccetto la parte di `state` come `heatR`/`baseMap`/`theme`/`win` che sono dentro `state` e quindi persistite.

---

## 4. Dipendenze esterne e come sono usate

| Servizio | Uso | URL/endpoint trovato nel codice | Righe |
|---|---|---|---|
| **Leaflet 1.9.4** (CDN unpkg) | Libreria mappa base | `<link>` CSS riga 10, `<script>` riga 487 | 10, 487 |
| **leaflet.heat 0.2.0** (CDN jsdelivr) | Layer heatmap densità luoghi | `<script src="https://cdn.jsdelivr.net/npm/leaflet.heat@0.2.0/dist/leaflet-heat.js">` | 488 |
| **CARTO Voyager** (tile raster) | Tile layer di default | `https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png` | 529 |
| **OpenTopoMap** (tile raster) | Tile layer "Topografica" | `https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png` | 530 |
| **OpenStreetMap standard** (tile raster) | Tile layer "Standard" | `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` | 531 |
| **Esri World Imagery** (tile raster) | Tile layer "Satellite" | `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}` | 532 |
| **OSRM (router.project-osrm.org, demo server pubblico)** | Calcolo percorso reale (driving), con retry senza esclusioni se fallisce con `exclude=motorway,toll` | `https://router.project-osrm.org/route/v1/driving/${coords}?overview=full&geometries=geojson&steps=true` | 602-605 |
| **Nominatim (nominatim.openstreetmap.org)** | Geocoding (nome → coordinate) nel form "Trova coordinate" | `https://nominatim.openstreetmap.org/search?format=json&limit=1&accept-language=it&q=...` | 1035 |
| **Open-Meteo forecast API** | Meteo attuale + previsione 3 giorni | `https://api.open-meteo.com/v1/forecast?...&current=temperature_2m,weather_code&daily=...&forecast_days=3` | 911 |
| **Open-Meteo archive API** | Clima medio storico del mese (5 anni) | `https://archive-api.open-meteo.com/v1/archive?...&daily=temperature_2m_max,temperature_2m_min,precipitation_sum` | 916 |
| **Open-Meteo elevation API** | Altimetria campionata lungo il percorso | `https://api.open-meteo.com/v1/elevation?latitude=...&longitude=...` | 931 |
| **Wikipedia IT (it.wikipedia.org)** | Estratto testo per "Descrizione automatica" | `https://it.wikipedia.org/w/api.php?origin=*&action=query&format=json&prop=extracts&exintro=1&explaintext=1&redirects=1&generator=search&gsrlimit=1&gsrsearch=...` | 1036 |
| **Google Maps (link esterno, non API)** | Apri percorso in Google Maps | `https://www.google.com/maps/dir/${lat},${lng}/...` | 634 |
| **Google Fonts** | Font Fraunces + Inter | `<link>` righe 11-12 | 11-12 |
| **Service Worker (`sw.js`, stesso progetto)** | Cache offline shell app; esclude esplicitamente tile mappa, OSRM, Open-Meteo, Nominatim, Wikipedia da qualunque cache pesante (sempre rete) | registrazione `navigator.serviceWorker.register("sw.js")` | 1177 (index.html), regola esclusione righe 17 di `sw.js` |

Nota: `computeRoute` (599) e `optimizeOrder`/tutte le funzioni di calcolo distanza usano `haversine` (613) come fallback locale quando OSRM non è raggiungibile, marcando i risultati con `estimated:true`.

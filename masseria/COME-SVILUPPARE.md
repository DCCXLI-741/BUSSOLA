# Masseria · come svilupparlo

Masseria è un gioco 3D in prima persona fatto con un solo file, `index.html`, senza librerie: il motore 3D è scritto a mano con WebGL.
Nel progetto di lavoro il file è diviso in parti, una per sezione (`/* ============ ... ============ */`):

1. **MOTORE 3D** (`gl.js`): matrici, shader (luce del sole, cielo, nebbia), costruttore di mesh low-poly (`box`, `cyl`, `blob`, `beam`, `wheel`).
2. **MODELLI** (`models.js`): olivo, mandorlo, filare di vite, persona, trattore, attrezzi, mietitrebbia.
3. **DATI** (`data.js`): clima della Murgia, colture con il loro calendario di lavori (`CROPS`), prodotti del consorzio (`ITEMS`), prezzi (`PROD`), servizi da chiamare (`SERVIZI`).
4. **SIMULAZIONE** (`sim.js`): calendario (6 giorni di gioco al mese), meteo con previsioni, ogni notte `giornoCampo()` fa crescere piante, erba e malattie; `calcResa()` calcola il raccolto moltiplicando tutte le tue scelte.
5. **MONDO** (`world.js`): masseria, muretti a secco, strade, campi colorati cella per cella.
6. **GIOCO** (`play.js`): la mappa (un dito sposta, due dita zoom e rotazione, rotella), il tocco su un campo.
7. **INTERFACCIA** (`ui.js`): barra in alto, nonno, telefono, fogli.
8. **IMPRESA** (`impresa.js`): il tempo che scorre (`nuovoGiorno`), le decisioni (`cercaDecisioni`, `shDecisione`), chi fa i lavori e quanto costa (`opzioni`, `assegna`), l'avanzamento giorno per giorno (`giornoLavori`), il raccolto trasformato (`processa`), gli investimenti (`STRUTTURE`, `STAFF`, `IMPIANTI`, `shInvesti`) e il bilancio (`shAzienda`).
9. **VITA** (`vita.js`): i personaggi (`GENTE`: nonno, Tonino, Michele del frantoio, Ruggiero, la banca), i messaggi con le risposte (`msg`, `shMessaggi`), quando dare acqua (`irriga`), le animazioni di ogni lavoro (`cinema`, `disegnaCinema`), la lista dei campi (`shCampi`) e i giorni passati mentre eri via (`recupera`), la guida del nonno (`chiediNonno`, `shNonno`: il primo anno ogni lavoro lo scegli tu e il tempo aspetta) i trattamenti fuori calendario (`CURE` in `sim.js`, `shLavoriCampo`), la vista per terreno (`vaiCampo`, `scorriCampo`, `aggiornaFsel`), i lavori programmati (`S.piani`, `shProgramma`) e il perito agrario che decide al posto tuo (`decideLui`, `peritoSubentra`).
10. **BORGO** (`borgo.js`): gli edifici in stile Clash (`EDI`: livelli, costi, giorni di cantiere, requisiti della Masseria), i cantieri e i capomastri (`costruisciEd`, `borgoCantieri`), le bolle da raccogliere (`S.rit`, `S.rac`, `raccogli`), i magazzini con la capienza, lo scoperto, il fido e il pignoramento (`borgoGiorno`, `fallimento`), gli imprevisti (`imprevisto`), i modelli 3D di ogni livello (`mEd`) e la selezione col tocco (`toccaMondo`, `aggiornaFsel`).
11. **AVVIO** (`main.js`): luce del giorno, disegno di ogni fotogramma, pulsanti.

## Prime missioni

**1. Il clima.** In `CLIMA` cambia `pp` di luglio (indice 6) da `.12` a `.4`: estate piovosa. Cosa succede alla mosca e alla peronospora?

**2. Un lavoro nuovo.** In `CROPS.olivo.ops` aggiungi un'operazione, per esempio `{id:'irrigazione',e:'💧',n:'Irrigazione di soccorso',win:[[6,1],[7,31]],best:[[6,15],[7,15]],why:'...'}`. Comparirà nell'agenda.

**3. Un modello 3D.** In `models.js` crea un pagliaio con `m.cyl(...)` e disegnalo in `costruisciMondo()`.

**4. Una coltura nuova.** Copia `mandorlo` in `CROPS`, chiamala `ciliegio`, cambia calendario e resa (Ferrovia, raccolta a maggio-giugno).

## Regole d'oro
- Una modifica alla volta, poi prova (F12 → Console per gli errori).
- I numeri sono indicativi: scrivi accanto da dove vengono.

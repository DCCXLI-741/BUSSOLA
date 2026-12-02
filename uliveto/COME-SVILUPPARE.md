# Uliveto · come svilupparlo

Uliveto è un unico file, `index.html`. Dentro ci sono tre parti, segnate da commenti `/* ============ ... ============ */`:

1. **DATI**: numeri, terreni, varietà, macchine, costi, PAC, eventi, lezioni e obiettivi. Qui si lavora quasi sempre.
2. **MOTORE**: come passano le stagioni, come si calcolano raccolto e bilancio.
3. **INTERFACCIA**: le schermate (`vTenuta`, `vNegozio`, `vConti`, `vTrofei`), i fogli che salgono dal basso (`shRaccolta`, `shAzione`…) e i pulsanti (`data-act`).

Le azioni di ogni stagione (le tessere con le icone) sono nella funzione `azioni()`; le squadre di raccolta in `const SQUADRE`; le missioni in `const MISSIONI`.

La schermata principale è solo la tenuta: `mappa()` + la cintura degli attrezzi `barra()`. Scegli un attrezzo, poi tocchi i campi: lo fa `lavora()` (o `lavoraTutti()`). Le scene a tutto schermo (potatura, trattore, scuotitore, frantoio, acquisto, macchina nuova, impianto) sono in `const SCN` e partono con `pov()`.

La tenuta disegnata sta in `mappa()` (cielo, colline, masseria e campi) e `campo()` (muretto a secco, alberi e lavori in corso: potatori, trattore, gocce, mosche, reti). Un singolo olivo si disegna in `albero()`; cosa succede quando lo tocchi è in `tocca()`. I suoni sono in `sfx()`, le feste in `celebra()`. La vendita a metà (olive, olio, bottiglie, magazzino) è in `frantoio()`, `olioCalc()` e `vendiOlio()`.

## Provarlo sul PC

1. Scarica `index.html` (su GitHub apri il file, poi il pulsante "Download raw file").
2. Fai doppio clic: si apre nel browser e funziona anche senza internet.
3. Modifica il file con un editor (consigliato: **Visual Studio Code**, gratuito), salva e ricarica la pagina con F5.

Se qualcosa non va, premi F12 e apri la scheda "Console": gli errori in rosso dicono la riga del problema.

## Pubblicarlo

Su github.com apri `uliveto/index.html`, tocca la matita ✏️, incolla il nuovo contenuto e premi **Commit changes**. Dopo un minuto è online su https://dccxli-741.github.io/BUSSOLA/uliveto/ e l'app sul telefono si aggiorna alla riapertura.

## Prime missioni

**Missione 1, cambiare un numero.** Cerca `const PREZZO0=4.5` e prova `9`, cioè il prezzo del 2025. Gioca un anno: come cambia il bilancio?

**Missione 2, un evento nuovo.** Cerca `const EVENTI=[` e copia una riga, per esempio quella della `grandine`. Cambia `id`, emoji, titolo, testo e l'effetto in `run(){...}`. Idea: "Vento di scirocco in fioritura" che porta `S.y.grandine=.9`.

**Missione 3, una macchina nuova.** In `const MACCHINE=[` aggiungi `{id:'trinciatrice',n:'Trinciatrice',e:'🌀',p:4000,d:'Trincia l’erba e i rami di potatura'}`. Comparirà da sola nel Mercato.

**Missione 4, una lezione nuova.** In `const LEZ={` aggiungi una voce con `e`, `t`, `p` (paragrafi), `n` (numeri chiave) e `q` (domanda). Poi sbloccala da un evento con `lez:'nome-lezione'`.

**Missione 5, la tua prima regola di gioco.** Fai in modo che con il trattore la potatura costi meno: dentro `azioni()` cerca `const pot=` e moltiplica il risultato per `mech()`.

**Missione 6, una squadra nuova.** In `const SQUADRE` aggiungi una squadra di raccolta (per esempio una vendemmiatrice a noleggio) e mostrala nel foglio della raccolta.

**Missione 7, un albero diverso.** In `albero()` aggiungi qualcosa che si vede solo in estate (`st===2`), per esempio una cicala 🦗 sul tronco. Poi in `tocca()` fai cadere un 🦗 quando tocchi l'albero d'estate.

**Missione 8, una scena tua.** In `const SCN` copia `macchina:` e chiamala `vendemmia:`; poi falla partire con `pov('vendemmia',{},()=>toast('fatto'))` da un pulsante.

## Regole d'oro

- Una modifica alla volta, poi prova.
- Tieni una copia del file prima di cambiare cose grosse.
- I numeri sono indicativi: quando ne cambi uno, scrivi accanto da dove viene (`// fonte: Ismea, ottobre 2026`).

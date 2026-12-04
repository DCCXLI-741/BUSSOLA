# Masseria · come svilupparlo

Masseria è un gioco 3D in prima persona fatto con un solo file, `index.html`, senza librerie: il motore 3D è scritto a mano con WebGL.
Dalla versione 5 è un gioco con una storia: capitoli, missioni, personaggi, stagioni a turni, lavori a tempo, minigiochi e ricompense.
Dalla versione 6 la storia ha un rivale (Rocco Malerba), una lista di sei avversari da battere uno alla volta, un tradimento, il pizzo e un finale.
Nel progetto di lavoro il file è diviso in parti, una per sezione (`/* ============ ... ============ */`):

1. **MOTORE 3D** (`gl.js`): matrici, shader con luce realistica, ombre vere (`SMAP`, `svuota`), texture procedurali del terreno e delle foglie, costruttore di mesh (`box`, `cyl`, `blob` con superfici morbide, `beam`, `wheel`).
2. **MODELLI** (`models.js`): olivo, mandorlo, filare, persona, trattore, attrezzi, mietitrebbia.
3. **DATI AGRONOMICI** (`data.js`) e **CAMPI** (`sim.js`): clima, colture, i lotti della mappa (`LOTTI`, `nuovoCampo`), salvataggio.
4. **MONDO** (`world.js`): masseria, muretti, strade, campi colorati cella per cella.
5. **EDIFICI 3D** (`edifici3d.js`): i modelli di ogni edificio a ogni livello (`mEd`), il cantiere, l'anello di selezione.
6. **DATI DEL GIOCO** (`dati5.js`): stagioni, lavori con tempi e costi (`LAV`, `CALEND`), rischi di fine stagione (`RISCHI`), prodotti e prezzi, edifici (`EDI5`), personaggi (`PG`), terreni (`TERRE`), trofei, i mezzi con livelli e usura (`MEZZI`) e le reti.
7. **EFFETTI** (`fx.js`): suoni, banner, forziere, monete che volano, scossa e lampo rosso.
8. **GIOCO** (`gioco.js`): lavori a tempo (`avviaLav`, `chiudiLav`), raccolto e scontrino (`previsione`, `raccolto`), frantoio e cantina, borsa (`tickPrezzi`, `vendi`), ordini (`TORD`, `nuovoOrdine`, `consegna`), edifici e cantieri, banca e prestiti, il cambio di stagione con i guai (`avantiStagione`) e il pignoramento (`gameOver`).
9. **STORIA** (`storia.js`): i capitoli (`CAP`), le missioni in fila (`Q`: testo, controllo, dove indicare, premio, dialoghi prima e dopo) e il motore dei dialoghi (`dialogo`).
10. **MINIGIOCHI** (`mini.js`): scuoti l'albero, taglia i succhioni, schiaccia le mosche.
11. **TRAMA** e **CONTI** (`conti.js`: il registro di entrate e uscite per categoria, `libro`, `shConti`). La trama (`trama.js`): la Lista dei Signori dell'olio e le sfide (`LISTA`, `SFIDE`, `sfAvvia`, `sfStato`, le carte premio), il nome dell'azienda (`chiediNome`), il fattore che fa partire i lavori (`fattoreTick`), il frantoio dei Malerba e la cooperativa (`molPrezzo`), il pizzo e i vandali (`pizzoScelta`, `vandalo`), le proteste, il mercato (`quota`, `trattieni`, `svendi`), il tradimento e il riscatto del frantoio (`riscatta`).
12. **RITRATTI** (`ritratti.js`): i volti dei personaggi disegnati in vettoriale (`VOLTI`: pelle, capelli, occhi, barba, vestiti, cappello), con battito di ciglia e bocca che parla.
13. **INTERFACCIA** (`ui5.js`): HUD, missione, bolle sopra il mondo, la mano che indica, tutte le schede.
14. **AVVIO** (`main5.js`): disegno del mondo e animazioni dei lavori, telecamera, tocchi, ciclo.

## Prime missioni

**1. Un personaggio nuovo.** In `PG` aggiungi `zia:{n:'Zia Rosa',e:'👵',c:'#a04a6a',bio:'...'}` e falle dire una riga in una missione di `Q`.

**2. Una missione nuova.** In `Q` copia la missione `ovile`, cambia `id`, `t`, `chk` e `premio`.

**3. Un lavoro nuovo.** In `LAV` aggiungi un lavoro e mettilo in `CALEND` nella stagione giusta.

**4. Una sfida diversa.** In `SFIDE` cambia il testo di un avversario; in `sfProva` e `sfStato` (in `trama.js`) cambia cosa deve fare e come si misura chi è avanti.

**5. Più difficile.** In `RISCHI` alza le probabilità, o in `gioco.js` alza le spese fisse di fine stagione.

## Regole d'oro
- Una modifica alla volta, poi prova (F12 → Console per gli errori).
- I numeri sono indicativi: scrivi accanto da dove vengono.

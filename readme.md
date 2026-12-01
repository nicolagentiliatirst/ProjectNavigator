# Project Navigator v11 — Abstract Markdown e metadati

## File inclusi
- `index.html`: applicazione senza dati OncoAI iniziali incorporati; utilizzabile su GitHub Pages.
- `oncoai.json`: archivio completo OncoAI con Part B aggiornata e budget Part C per gli 11 partner.
- `readme.md`: queste istruzioni.

## Avvio
1. Aprire `index.html`.
2. In **Dati & backup**, importare `oncoai.json`.
3. Se è già presente un progetto nel localStorage, esportare prima il proprio backup e confermare la sostituzione; F5 non cancella i dati precedenti.

## Budget e costi
La pagina Budget e costi ha il filtro **Partner (selezione multipla)** con caselle di controllo. È stato rimosso il filtro Paesi. Con un filtro di più partner, gli importi e i MP vengono sommati.

Il budget è derivato da `PartC_OncoAI - Final_12_10_26.xlsx`, foglio `Simplified Budget Table`, righe 9-19 e totali riga 20. Comprende: personale, subappalti, viaggi e soggiorni, ammortamento delle attrezzature, altri beni/lavori/servizi, costi indiretti, costo eleggibile e contributo richiesto. Costi e contributi sono **distinti**.

Il costo medio mensile del personale è calcolato come totale budget personale / MP attribuiti al partner dalla Part B; serve per stime, non è un costo individuale certificato. La ripartizione del personale per WP usa i MP per partner/WP; le categorie non-personale non vengono assegnate a WP o mesi senza evidenza documentale. I costi mensili visualizzati sono quindi stime del solo personale.

**Dati importanti:** Part C associa costi a `Muuza` e la Part B rivista a `MUUZA`, coerenti tra loro, ma non attribuire gli importi a UCD senza una nuova fonte economica. Gli importi forniti dalla Part C non certificano la spesa rendicontata.

## Pubblicazione
Caricare `index.html` sul repository GitHub Pages. Non pubblicare `oncoai.json` se deve rimanere riservato. Il browser conserva i dati locali (`localStorage`) e il JSON serve come backup/portabilità.

## Abstract Markdown e identità del progetto (v11)
Nella pagina **Abstract** sono presenti due comandi:
- **Titolo e sottotitoli**: cambia titolo, nome breve, sottotitolo descrittivo e intestazioni delle quattro sezioni. I campi sono salvati in `project.meta.name`, `shortName`, `subtitle`, `abstractHeadings`.
- **Modifica contenuti**: modifica le quattro sezioni in Markdown (`project.meta.abstract.structure`, `objectives`, `innovation`, `challenges`), con anteprima e salvataggio.

La resa Markdown supporta titoli `#`, elenchi, testo **grassetto**, *corsivo*, `codice`, link HTTP(S), citazioni e separatori. Il contenuto è escapato prima della formattazione: HTML arbitrario e immagini esterne non sono interpretati. Il motore è incorporato in `index.html` e funziona offline.

**Compatibilità:** i JSON esistenti senza `subtitle` o `abstractHeadings` continuano a funzionare. Prima di importare `oncoai.json` in un browser con modifiche locali, esportare un backup.


## Versione 12 — Partner & Team

- Anagrafica partner ampliata dalla Part A: acronimo, nome completo, ragione sociale, PIC, P. IVA, CF (solo se disponibile), classificazione e descrizione, sede, regione, Paese, sito, coordinate.
- Tutti i campi della scheda partner sono modificabili, compreso l’acronimo. Il cambio aggiorna i riferimenti strutturati nel progetto e nei dati operativi del browser.
- Zoom con pulsanti o rotella, pan tramite trascinamento della mappa geografica offline.
- Nessun codice fiscale è stato dedotto automaticamente da una partita IVA.
- La Part A indica UCD anziché MUUZA. Le allocazioni e il budget della precedente Part B/Part C associati a MUUZA non sono trasferiti a UCD: serve una fonte economica aggiornata per completarli.
- I referenti nominativi presenti in Part A sono **contatti**, non automaticamente personale rendicontabile: non sono stati inseriti come ricercatori senza evidenza di contratto e ruolo operativo.
- La mappa usa le coordinate indicative già presenti oppure quelle inserite manualmente, e non invia dati a servizi esterni.

**Avvertenza sull'aggiornamento:** esporta un backup del browser prima di importare il nuovo JSON: l'importazione sostituisce il dataset locale.

I referenti organizzativi presenti in Part A sono conservati nel profilo partner sotto `contacts` e visualizzati nella scheda di modifica; non sono automaticamente classificati come ricercatori rendicontabili.

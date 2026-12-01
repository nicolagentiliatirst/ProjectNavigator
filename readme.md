# Project Navigator v10 — Budget Part C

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

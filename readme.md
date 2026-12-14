# Project Navigator v13.4 — 14 dicembre 2026

## Nuovo Gantt
- Filtro per Work Package, combinabile con il filtro partner e l’ordinamento task.
- Visualizzazione opzionale di deliverable (rombo giallo) e milestone (cerchio viola) su righe dedicate, allineate ai mesi del Gantt.
- Click su marker per aprire il dettaglio; i filtri vengono salvati in `state.settings` e inclusi nell’esportazione JSON.
- Con un partner selezionato, gli eventi vengono filtrati sulla responsabilità `lead` documentata; le attività continuano a usare lead e partecipanti.
- Le rappresentazioni dei periodi non sono state modificate; le scadenze derivano esclusivamente dai mesi presenti nel JSON.

## Dati
Il file `oncoai.json` incluso riprende l’ultimo archivio IRST aggiornato. Come da release precedenti, le allocazioni IRST di dettaglio non sostituiscono automaticamente il budget ufficiale.

## Installazione
Estrarre `index.html`, `oncoai.json` e `readme.md`. Aprire `index.html` in un browser e importare `oncoai.json` dalla sezione Dati & backup. Il file HTML non contiene i dati specifici del progetto.

## Importante
Se nel browser sono presenti modifiche locali, esportare un backup prima di importare il JSON: l’importazione sostituisce lo stato locale. In GitHub Pages mantenere `oncoai.json` escluso dalla pubblicazione mediante `.gitignore`.

---

# Project Navigator v13.3 — 1 dicembre 2026

## Aggiornamenti
- **Avanzamento unico:** la modifica di stato e percentuale in qualsiasi scheda task aggiorna la stessa registrazione, usata da Gantt e Panoramica. Il Gantt evidenzia la percentuale e la Panoramica visualizza task completati, in corso e avanzamento medio non ponderato.
- **Tariffe mensili:** nella rendicontazione del personale, scegli un ricercatore e premi **Imposta / modifica tariffa mensile**. Specifica validità temporale e costo per MP; l'importo è ricalcolato dalla tariffa attiva × mesi-persona. Le tariffe si possono gestire anche in Partner & Team, nella scheda della persona.
- **Esplora progetto:** i nominativi sono in evidenza, mentre gli ID interni restano in piccolo e secondari.
- Persistenza in browser e backup JSON completo mantenuti.

**Nota contabile:** la tariffa inserita è un costo gestionale per MP; non è automaticamente la tariffa eleggibile secondo le regole del finanziatore. Verificare con amministrazione prima della rendicontazione definitiva.

# Project Navigator v13.1 — 1 dicembre 2026

## Novità

- **Gantt:** selettore di ordinamento **WP e numero task** (predefinito) oppure **data di inizio prevista**. Gli ID sono confrontati numericamente (`T3.10` segue `T3.9`), indipendentemente dal mese di partenza.
- **Logo:** il PNG OncoAI fornito con il progetto è incorporato in `oncoai.json` come URI `data:image/png;base64,...`, sia in `project.identity` sia in `data.identity` per compatibilità con i backup.
- Il logo viene mostrato nell'intestazione e nell'Abstract, e può essere modificato o eliminato da **Dati & backup → Identità del progetto**. L'esportazione completa lo conserva nel JSON.
- Il logo incorporato è raster (PNG), **non è un SVG vettoriale**. Nessun file immagine separato è necessario.

## Distribuzione

Il pacchetto contiene esclusivamente `index.html`, `oncoai.json`, `readme.md`. L'HTML non include i dati della proposta; importarli da Dati & backup. Se hai dati locali, esportali prima di importare il nuovo JSON.

# Project Navigator v13.0 — 1 dicembre 2026

## Novità
- Allineamento a destra dei valori numerici nelle tabelle (valute, percentuali, mesi-persona e conteggi).
- PERT completo: 38 nodi corrispondenti ai 38 task presenti nel progetto. Conservate le 24 dipendenze già modellate; i task precedentemente assenti non ricevono collegamenti inventati.
- Scheda Partner & Team: contatti nominativi del documento `PartA_OncoAI_Final.docx`, con qualifica, posizione/ruolo, tipo di referente, fonte e casella *Personale rendicontabile verificato*. Senza conferma, i nominativi non sono automaticamente classificati come personale rendicontabile, e i costi/contratti non sono inventati.

## Importante
Il JSON è il dato pre-caricato della nuova versione. Se hai inserito informazioni nel browser, **esporta prima un backup**, perché importare il JSON sostituisce lo stato locale.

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


## Versione 12.1 — Stato del progetto e numero release

- La dicitura nell'intestazione è ora dinamica: se l'app contiene oggetti del progetto mostra il nome breve e **progetto caricato**, altrimenti **Nessun progetto caricato**. Si aggiorna dopo importazione JSON, svuotamento e modifiche al progetto, anche dopo F5.
- La versione software e la data di rilascio sono mostrate nel piè di pagina laterale: **v12.1 — 1 dicembre 2026**.
- I dati del progetto e la chiave localStorage restano invariati rispetto alla v12 per conservare la compatibilità.


## Novità v13.3 — Tema e colori

Nella sezione Dati & backup → Identità del progetto è disponibile il pannello **Tema e colori**: 12 colori modificabili per header, menu, sfondo, schede, testi, accento e quattro tipologie di barre Gantt; selezione del font fra cinque famiglie di sistema; anteprima immediata e ripristino palette predefinita. Il tema è salvato in `identity.theme` nel JSON e nel localStorage. I vecchi archivi rimangono compatibili e adottano i colori predefiniti se non contengono `identity.theme`. Il selettore “Colore principale” preesistente continua a funzionare.

**Avvertenza:** è possibile selezionare combinazioni con scarso contrasto; privilegiare abbinamenti leggibili. La distinzione semantica di errori e percorso critico PERT resta indipendente dal tema.

# Project Navigator — pacchetto v9.2

Pacchetto con **motore applicativo separato dai dati**.

## Contenuto

- `index.html` — Applicazione neutra per browser e GitHub Pages, inizialmente vuota. La pagina Abstract mostra gli obiettivi O1–O5 se presenti nel JSON importato.
- `oncoai.json` — Modello del progetto OncoAI con partner aggiornati dalla tabella a pagina 1 del file **CURRENT DRAFT PART B_molit.pdf**, più i cinque obiettivi O1–O5 alle pagine 2–3.
- `readme.md` — Questo file.

## Come importare

Apri `index.html` e usa **Dati & backup → Importa archivio JSON**, selezionando `oncoai.json`. Se l'app contiene già dati nel browser, esporta prima un backup. Gli aggiornamenti locali non sono presenti nel JSON qui fornito.

## Importante: stato della nuova bozza

1. La lista è di **11 partner**. **UCD (University College Dublin)** sostituisce MUUZA nel nuovo elenco, ma non è lo stesso soggetto: nessun budget, mese-persona o incarico di MUUZA è stato attribuito automaticamente a UCD. I valori zero iniziali di UCD nei mesi-persona sono **placeholder tecnici**, non un budget approvato. Le allocazioni degli altri partner provengono dal precedente modello e richiedono verifica.
2. Il file allegato contiene dati **non ancora riconciliati**: nella descrizione generale (pagina 8) parla di **6 WP**, mentre la tabella dettagliata (pagina 9) ne elenca **9**, e talune associazioni degli obiettivi ai WP differiscono. I vecchi **9 WP, 38 task e 30 deliverable** sono stati conservati per non sovrascrivere l'archivio operativo precedente. Sono da verificare prima di usarli come quadro contrattuale.
3. Nei vecchi task **T2.2** e **T6.3** rimane citata MUUZA; non è stata rinominata UCD in quei task perché ciò avrebbe inventato un incarico. La nuova lista partner, invece, non include MUUZA.
4. Gli obiettivi O1–O5 sono riportati **in italiano**, fedeli alle pagine 2–3 del nuovo draft, con scadenze M12, M20, M22, M24, M27, M30. Gli eventuali mapping WP sono quelli dichiarati nella sezione obiettivi e richiedono confronto con la tabella WP.
5. Il contenuto `oncoai.json` è un modello iniziale aggiornato, **non** una copia delle modifiche che hai salvato soltanto nel tuo browser.

## GitHub Pages e dati riservati

Pubblica il solo `index.html` (e il README se desideri). Mantieni `oncoai.json` fuori dal repository se vuoi evitare la diffusione dei dati. Aggiungi al `.gitignore`:

```gitignore
/oncoai.json
```

Il `.gitignore` non cancella vecchie pubblicazioni o commit già tracciati. L'app statica usa la memoria locale del browser, senza condivisione automatica tra utenti.

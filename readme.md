# Project Navigator — pacchetto v9.1

Il pacchetto separa il **motore dell'applicazione** dai **dati OncoAI**.

## File

- `index.html` — Applicazione Project Navigator per browser/GitHub Pages, inizialmente **senza dati di progetto**.
- `oncoai.json` — Archivio JSON completo **dei dati iniziali disponibili nella versione 9.0 di OncoAI**: 11 partner, 9 WP, 38 task, 30 deliverable, milestone, reticolo PERT, budget/PM e abstract. Le sezioni gestionali non compilate (es. ricercatori, registrazioni rendicontazione, note e allegati) sono vuote. Non contiene eventuali modifiche salvate soltanto nel tuo browser.
- `readme.md` — Questo documento.

## Avvio locale

1. Apri `index.html` con un browser moderno.
2. In **Dati & backup**, scegli **Importa archivio JSON** e seleziona `oncoai.json`.
3. Verifica gli elementi importati e lavora normalmente.
4. Per salvare **anche le modifiche locali**, usa **Esporta progetto e dati JSON** nell'app. Conserva tale esportazione come backup successivo.

Nota: il browser può mantenere dati di visite precedenti in `localStorage` sullo stesso sito. Per verificare l'avvio vuoto utilizza una finestra privata o cancella i dati del sito.

## Pubblicazione su GitHub Pages

Pubblica il solo `index.html` come pagina iniziale nella radice del repository. **Non pubblicare `oncoai.json` se deve restare riservato.** Metti nel file `.gitignore`:

```gitignore
/oncoai.json
```

Il `.gitignore` non impedisce la pubblicazione di un file già tracciato: se necessario rimuovilo dall'indice con `git rm --cached oncoai.json` e crea un commit. La rimozione non cancella le copie presenti nei commit precedenti.

La versione GitHub Pages è statica: l'importazione JSON e le modifiche vengono salvate nel browser locale e **non** sono sincronizzate con altri utenti.

## Compatibilità

`oncoai.json` usa lo schema di importazione **`OncoAI-full-v4`** previsto da questa applicazione. Contiene il modello completo del progetto iniziale e le strutture gestionali, anche quando vuote. Non è un'esportazione live dal browser dell'utente.

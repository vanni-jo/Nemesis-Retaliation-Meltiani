# Meltiani Companion – per Nemesis: Retaliation

Progetto pronto per GitHub Actions che incapsula la tua app HTML/CSS/JS dei **Meltiani** dentro un'app Android (`.apk`) tramite **Capacitor 7**.

## Struttura del progetto

- `www/index.html` — la tua app preliminare (`Meltiani – companion per Nemesis.html`, copiata invariata byte per byte)
- `package.json` — dipendenze Capacitor (`7.4.4`)
- `capacitor.config.json` — nome app (`Meltiani Companion`), ID pacchetto (`it.meltiani.nemesis`), colore sfondo (`#04262a`) e gestione safe-area/edge-to-edge Android
- `.github/workflows/build-apk.yml` — workflow GitHub Actions che compila automaticamente l'APK debug ad ogni push su `main`/`master` o su avvio manuale
- `.gitignore` — file locali esclusi dal repository

## Come generare l'APK su GitHub

1. **Estrai** questo archivio `.zip` sul computer (non caricare il file `.zip` compresso su GitHub).
2. Su GitHub, crea un **nuovo repository** vuoto (pubblico se vuoi minuti GitHub Actions gratuiti).
3. Carica **tutti i file estratti** nel repository mantenendo la struttura di cartelle:
   - `package.json`
   - `capacitor.config.json`
   - `README.md`
   - `.gitignore`
   - `www/index.html`
   - `.github/workflows/build-apk.yml`

   > **Attenzione alle cartelle nascoste:** su Windows/macOS `.github` e `.gitignore` possono essere nascosti. Dopo il caricamento controlla sul repository che esista il file `.github/workflows/build-apk.yml`; se manca, crealo dalla pagina del repository con **Add file → Create new file**, scrivi esattamente `.github/workflows/build-apk.yml` come nome e incolla il contenuto del file.
4. Fai commit su `main`: poi apri la scheda **Actions** del repository. Vedrai partire il workflow **Build Android APK** (richiede in genere 2–5 minuti). Puoi anche avviarlo manualmente da **Actions → Build Android APK → Run workflow**.
5. Quando compare la spunta verde, entra nella run completata, scorri fino a **Artifacts** e clicca **Meltiani-Companion-APK**.
6. GitHub scaricherà uno `.zip`: estrailo per ottenere `Meltiani-Companion-debug.apk`.
7. Apri `Meltiani-Companion-debug.apk` sul telefono Android e consenti l'installazione da origini sconosciute per il file manager/browser usato.

## Come aggiornare l'app in futuro

1. Sostituisci `www/index.html` con la nuova versione (mantenendo il nome `index.html`).
2. Fai commit su `main` (o avvia manualmente il workflow da **Actions**).
3. Scarica il nuovo APK da **Artifacts**.

*Nota sulla firma debug:* poiché ogni run di GitHub Actions genera un runner pulito con una nuova chiave di debug temporanea, per installare una nuova versione potresti dover prima disinstallare la vecchia (il che azzera il `localStorage`). Quando l'app sarà definitiva, puoi aggiungere un keystore fisso salvato nei GitHub Secrets per permettere aggiornamenti sopra l'app esistente senza perdere le partite salvate.

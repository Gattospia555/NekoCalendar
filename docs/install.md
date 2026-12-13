# Installare NekoCalendar su Windows

## Scaricare

1. Apri la pagina delle release: https://github.com/Gattospia555/NekoCalendar/releases/latest
2. Scarica **`NekoCalendar_<versione>_x64-setup.exe`** (consigliato) oppure il pacchetto `.msi` (per chi installa per più persone sullo stesso PC).
3. Apri il file scaricato e segui l'installazione: non servono permessi di amministratore, NekoCalendar si installa solo per il tuo utente.

Requisiti: Windows 10 o 11 a 64 bit. Se manca, l'installer scarica WebView2 da Microsoft (su Windows 11 c'è già).

## L'avviso di Windows SmartScreen

L'installer non è ancora firmato con un certificato di firma del codice (costa, e il budget del progetto è 0 €). Per questo al primo avvio Windows può mostrare **"Windows ha protetto il PC"**.

1. Clicca **Ulteriori informazioni**.
2. Controlla che come autore ci sia il file scaricato da GitHub (editore "sconosciuto").
3. Clicca **Esegui comunque**.

Per essere sicuro che il file sia quello pubblicato puoi confrontare la sua impronta SHA-256 con quella mostrata accanto al file nella pagina della release: in PowerShell, `Get-FileHash .\NekoCalendar_<versione>_x64-setup.exe`.

### Come togliere l'avviso senza spendere

| Strada                                                        | Costo                        | Note                                                                                                                                                                            |
| ------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Microsoft Store con pacchetto MSIX**                        | Gratis (account individuale) | Lo Store firma il pacchetto, lo ospita e lo aggiorna. Serve preparare un pacchetto MSIX; abilita anche le notifiche programmate di Windows (ADR-0004). Consigliata dopo la 1.0. |
| Firma gratuita per progetti open source (SignPath Foundation) | Gratis, su domanda           | Licenza open source (MIT va bene), verifica in due passaggi per chi pubblica, compilazione dalla CI pubblica; come editore compare SignPath Foundation.                         |
| Microsoft Store con installer `.exe`/`.msi`                   | Gratis l'account, ma…        | Lo Store chiede comunque un installer firmato con un certificato riconosciuto: torna il costo.                                                                                  |
| Certificato di firma del codice o Azure Artifact Signing      | A pagamento                  | Escluso dal budget.                                                                                                                                                             |

## Aggiornare

Dalla 1.0 NekoCalendar si aggiorna da solo:

1. Poco dopo l'avvio controlla se su GitHub c'è una versione nuova (lo puoi fare anche tu: Impostazioni → Aggiornamenti → **Cerca aggiornamenti**).
2. Se c'è, in alto compare un avviso: clicca **Installa e riavvia**, oppure **Più tardi**.
3. Compare una piccola barra di avanzamento, poi NekoCalendar si riapre da solo.

I tuoi dati restano dove sono (`%APPDATA%\com.catdevstudio.nekocalendar`). L'app installa solo aggiornamenti firmati con la chiave del progetto (ADR-0015).

## Pubblicare una nuova versione (per il proprietario)

Una volta sola: la chiave che firma gli aggiornamenti.

1. Nella cartella del progetto fai doppio clic su `scripts\crea-chiave-aggiornamenti.cmd`. Crea la chiave in `%USERPROFILE%\.tauri\nekocalendar.key` e scrive la chiave pubblica in `chiave-pubblica.txt` nella cartella del progetto.
2. Su GitHub: repository → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**. Nome `TAURI_SIGNING_PRIVATE_KEY`, valore: il contenuto del file `nekocalendar.key` (lo script lo copia già negli appunti, basta incollare). Crea anche `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` con la password che hai scelto, e `RELEASE_TOKEN`: un token fine-grained con permesso "Contents: read and write" solo sul repository pubblico NekoCalendar.
3. La chiave pubblica va in `src-tauri/tauri.conf.json`, al posto di `CHIAVE-PUBBLICA-DA-INSERIRE`.
4. Salva una copia di `nekocalendar.key` e della password in un posto sicuro (chiavetta, gestore di password): senza, le versioni installate non accettano più aggiornamenti.

A ogni versione: aggiorna il numero in `package.json`, `src-tauri/Cargo.toml` e `src-tauri/tauri.conf.json`, scrivi le note nel `CHANGELOG.md`, unisci la pull request e crea il tag `vX.Y.Z`. Il workflow `release.yml` compila gli installer firmati e pubblica la release, con `latest.json`, nel repository pubblico [Gattospia555/NekoCalendar](https://github.com/Gattospia555/NekoCalendar) (il codice resta nel repository privato NekoCalendar-Dev): le app installate propongono l'aggiornamento al loro avvio successivo.

## Disinstallare

Impostazioni di Windows → App → App installate → NekoCalendar → Disinstalla. I dati restano nella cartella `%APPDATA%\com.catdevstudio.nekocalendar`: cancellala se vuoi togliere anche calendari, allegati e backup. Se usavi l'account Neko, prima cancella i dati dal cloud dalla finestra "Account Neko".

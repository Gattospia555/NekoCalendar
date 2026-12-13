# Informativa sulla privacy di NekoCalendar

> **Bozza del 10 dicembre 2026, da far verificare a un professionista legale prima della pubblicazione.** Non sostituisce una consulenza. Le parti tra parentesi quadre vanno completate dal titolare.

## In breve

- NekoCalendar funziona **senza account**: in quel caso tutti i tuoi dati restano sul tuo PC e noi non riceviamo nulla.
- Se crei un **account Neko** (facoltativo), una copia dei tuoi calendari e dei tuoi allegati va su server nell'**Unione Europea**, per tenerli uguali su tutti i tuoi dispositivi e per i backup.
- **Niente pubblicità, niente statistiche, niente profilazione.** Non vendiamo e non condividiamo i tuoi dati.
- Puoi **esportare** e **cancellare** i tuoi dati dall'app in qualsiasi momento.

## 1. Chi è il titolare

Titolare del trattamento: [nome e cognome o ragione sociale] ("CatDevStudio"), [indirizzo], email: [indirizzo di contatto]. Per qualsiasi domanda sulla privacy scrivi a questo indirizzo.

## 2. Quali dati trattiamo e perché

| Dati                                                                                                              | Quando                      | Perché                                                  | Base giuridica (GDPR)                           |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------- | ------------------------------------------------------- | ----------------------------------------------- |
| Calendari, eventi, promemoria, allegati, impostazioni                                                             | Sempre, **solo sul tuo PC** | Far funzionare il calendario                            | Non li riceviamo: restano sul tuo dispositivo   |
| Indirizzo email                                                                                                   | Solo con l'account Neko     | Accesso con codice via email, comunicazioni di servizio | Esecuzione del contratto (art. 6.1.b)           |
| Copia di calendari, eventi, eccezioni, allegati e backup                                                          | Solo con l'account Neko     | Sincronizzazione tra i tuoi dispositivi e backup        | Esecuzione del contratto (art. 6.1.b)           |
| Dispositivi collegati: nome del PC, piattaforma, versione dell'app, sessione, ultimo accesso                      | Solo con l'account Neko     | Mostrarti i dispositivi e permetterti di scollegarli    | Esecuzione del contratto (art. 6.1.b)           |
| Dati tecnici di accesso (indirizzo IP, data e ora, esito) registrati dal fornitore del servizio di autenticazione | Solo con l'account Neko     | Sicurezza, protezione da accessi ripetuti               | Legittimo interesse alla sicurezza (art. 6.1.f) |

Non raccogliamo dati sulla posizione, contatti, statistiche d'uso o crash report. Il contenuto dei tuoi eventi non viene letto né analizzato da nessuno.

## 3. Dove stanno i dati e chi li tratta per noi

- **Sul tuo PC**: database e allegati nella cartella dell'app (`%APPDATA%\com.catdevstudio.nekocalendar`). La sessione dell'account è cifrata con la protezione dati di Windows.
- **Supabase Inc.** (fornitore del database, dell'autenticazione e dell'archivio file), con i dati in un centro dati nell'Unione Europea (Irlanda). Supabase agisce come responsabile del trattamento con un accordo sul trattamento dei dati (DPA). Eventuali accessi dall'esterno dell'UE per assistenza tecnica sono coperti dalle clausole contrattuali standard della Commissione europea.
- **[Fornitore del servizio email, es. Brevo SAS, Francia]**, solo per inviare il codice di accesso via email.

L'account Neko è **condiviso con le altre app Neko** (per esempio NekoTune): lo stesso indirizzo email e lo stesso accesso valgono per tutte. I dati del calendario restano separati e sono visibili solo a te.

## 4. Per quanto tempo

- Dati sul PC: finché non li cancelli o disinstalli l'app.
- Dati dell'account: finché tieni l'account. I backup nel cloud sono al massimo 7 (i più vecchi si cancellano da soli).
- Se cancelli i dati del cloud o l'account dall'app, i dati vengono cancellati subito dal database; le copie di sicurezza del fornitore scompaiono entro [30] giorni.

## 5. I tuoi diritti

Puoi chiedere di accedere ai tuoi dati, correggerli, cancellarli, limitarne il trattamento, opporti e riceverli in un formato leggibile (portabilità). Molte cose le puoi fare **direttamente dall'app**:

- **Esportare**: Impostazioni → Dati → backup (`.nekobackup`), calendari in `.ics` o `.csv`.
- **Cancellare i dati dal cloud** o **l'intero account Neko**: finestra "Account Neko" → "Cancellare i dati".
- **Scollegare un dispositivo**: finestra "Account Neko" → "Dispositivi collegati".

Per tutto il resto scrivi a [indirizzo di contatto]. Rispondiamo entro un mese. Hai anche il diritto di presentare reclamo al **Garante per la protezione dei dati personali** (www.garanteprivacy.it).

## 6. Minori

Per creare un account Neko devi avere almeno **14 anni** (età del consenso digitale in Italia, art. 2-quinquies del Codice privacy) oppure il consenso di un genitore o di chi ne fa le veci. L'app senza account si può usare a qualsiasi età. Non mostriamo pubblicità e non profiliamo nessuno.

## 7. Sicurezza

Connessioni sempre cifrate (TLS), accesso ai dati del cloud limitato a ogni singolo utente (Row Level Security), verifica in due passaggi facoltativa, nessuna chiave segreta nell'app. Dettagli tecnici: [docs/security.md](../security.md).

## 8. Modifiche

Se questa informativa cambia, lo diciamo nelle note di rilascio e nell'app. La data in alto indica l'ultima versione.

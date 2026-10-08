# MailMind — installer e aggiornamenti

[Scarica l'ultima versione pubblicata](https://github.com/Angelo-Arato/mailmind-releases/releases/latest).

La release pubblica attuale è **0.5.6** (Mac e Windows). La **0.5.7**, con gli
aggiornamenti di sicurezza e la prima build Linux, è in bozza con i pacchetti
Mac e Linux verificati. GitHub blocca ancora la compilazione Windows per un
problema di pagamenti o limite di spesa dell'account. La bozza è visibile solo
agli account autorizzati; non è ancora distribuita come aggiornamento completo.

Distribuito da **Phaenomena Srl**. Contatto privacy e sicurezza:
**arato@phaenomena.it**. Questo repository contiene gli installer ufficiali;
il repository di sviluppo dell'applicazione è privato.

| Computer | Pacchetto |
| --- | --- |
| Mac Apple Silicon (serie M) | `MailMind_macOS_arm64_VERSION.dmg` |
| Mac Intel | `MailMind_macOS_x64_VERSION.dmg` |
| Windows a 64 bit | `MailMind_Setup_x64_VERSION.exe` |
| Linux x64, dalla 0.5.7 | `MailMind_Linux_x64_VERSION.AppImage` |

Su Mac apri il DMG e trascina **MailMind.app** in **Applicazioni**. Su Windows
apri l'installer. Le build Mac 0.5.7 richiedono macOS 15 o successivo.
Su Linux rendi eseguibile l'AppImage e avviala; la build usa Debian 12 x64
(glibc 2.36). Per la lettura vocale servono Speech Dispatcher, una voce e
un'uscita audio configurati sul sistema. Nella 0.5.7 l'anteprima STEP/STP è sospesa
per vulnerabilità nelle dipendenze native: puoi salvare il file e aprirlo
con un programma CAD aggiornato. Le altre anteprime restano disponibili.

In **Impostazioni → Aggiornamenti** puoi controllare e scaricare le nuove
versioni, poi scegliere **Installa e riavvia**. Database, email e allegati
personali sono conservati separatamente dall'applicazione. Non eliminarne la
cartella quando sostituisci l'app.

Dalla versione **0.5.7** il client verifica anche il manifest Ed25519 del
publisher, con versione, piattaforma, dimensione e SHA-256 degli installer.
Le release dalla 0.5.7 includeranno `SHA256SUMS.txt`, `release-manifest.json` e
`release-manifest.sig`. Scarica la prima installazione da questa pagina.

Gli installer non dispongono di notarizzazione Apple o certificato
Authenticode Windows: il sistema operativo può mostrare un avviso sullo
sviluppatore. La firma del manifest dell'applicazione non sostituisce queste
firme del sistema operativo.

Dalla 0.5.7: **Aiuto → Privacy e trattamento dei dati**. La scheda descrive le
funzioni locali e i servizi facoltativi; l'azienda deve integrare l'informativa
per la configurazione effettiva e formalizzare i relativi accordi e procedure.
Le licenze dei componenti GUI, crittografici e delle anteprime sono incluse nei
pacchetti 0.5.7.

I collegamenti **Source code (zip/tar.gz)** sono generati automaticamente da
GitHub e contengono soltanto il README di questo repository, non il codice
dell'applicazione. Il canale pubblico conserva soltanto la release più recente.

# MailMind

**[Scarica MailMind](#prima-installazione)** · [Anteprima delle prossime versioni](https://www.phcoding.it/mailmind/index.html#novita) · [Novità della 0.5.52](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.52) · [Tutte le versioni](https://github.com/Angelo-Arato/mailmind-releases/releases)

MailMind riunisce posta, agenda e allegati. Puoi usare l’AI locale e gestire più caselle nello stesso archivio. Questa pagina raccoglie i pacchetti ufficiali distribuiti da **Phaenomena S.r.l. — phCoding Division**.

## In anteprima · 17 dicembre 2026

Le build **0.5.53 per Windows e Mac** e **0.7.12 (37) per Android e iOS** sono in preparazione. I collegamenti nella tabella portano alle versioni già pubblicate.

- **Desktop 0.5.53** migliora la ricerca nell’archivio allegati e conserva la selezione in Da leggere. Agenda aggiorna solo i giorni modificati. Conoscenza AI salva in background e Newsletter controlla la bozza prima di accodare un invio.
- **Mac** avrà un’anteprima di sviluppo per Apple Silicon e Intel, da installare manualmente. I DMG hanno firma ad hoc e sono privi di notarizzazione Apple.
- **Android e iOS 0.7.12** mantengono la posizione nella posta da leggere. Nelle cartelle IMAP stabili, l’app recupera soltanto le intestazioni mancanti. Lettura e stella vengono salvate in un registro cifrato. Il calendario è in italiano e i comandi si adattano agli schermi piccoli e ai caratteri grandi.

[Guarda le schermate e le novità di MailMind](https://www.phcoding.it/mailmind/index.html#novita)

## Prima installazione

| Piattaforma | Download | Come scegliere |
| --- | --- | --- |
| Windows x64 | [Setup 0.5.52](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.52/MailMind_Setup_x64_0.5.52.exe) | Esegui il file EXE su Windows a 64 bit. |
| Mac Apple Silicon | [DMG arm64 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind_macOS_arm64_0.5.51.dmg) | Chip Apple della serie M, macOS 15 o successivo. |
| Mac Intel | [DMG x64 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind_macOS_x64_0.5.51.dmg) | Processore Intel, macOS 15 o successivo. |
| Linux x64 | [AppImage 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind_Linux_x64_0.5.51.AppImage) | Rendi il file eseguibile e avvialo. |
| Debian amd64 | [Pacchetto .deb 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/mailmind_0.5.51_amd64.deb) | Usa il gestore dei pacchetti del sistema. |
| Android | [APK 0.7.10 (34)](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.49/MailMind-0.7.10-build34-android.apk) | Installa il pacchetto Android firmato. |
| iPhone e iPad | [Guida a TestFlight](https://testflight.apple.com/) | La build 0.7.12 (37) è stata inviata ad Apple. Gli invitati al gruppo interno possono installarla quando compare in TestFlight. |

Su Mac, controlla il chip o il processore in **Informazioni su questo Mac**. Apri il DMG corrispondente e trascina **MailMind.app** in **Applicazioni**. Su Linux, per la lettura vocale servono Speech Dispatcher, una voce e un’uscita audio configurati.

[Informazioni sulle app mobili e assistenza](https://www.phcoding.it/mailmind/index.html#download).

## Aggiornare una copia esistente

Su Windows apri **Impostazioni → Aggiornamenti → Controlla ora**, scarica la 0.5.52 e scegli **Installa e riavvia**. Per macOS e Linux l’ultima versione pubblica disponibile è la **0.5.51**, che puoi scaricare dalla tabella. Se sostituisci l’app, conserva la cartella dei dati personali.

L’aggiornamento integrato verifica il manifest Ed25519 e controlla versione, piattaforma, dimensione e impronta SHA-256. Per i download manuali consulta le impronte SHA-256 della [0.5.52 per Windows](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.52/SHA256SUMS.txt), della [0.5.51 per Mac e Linux](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/SHA256SUMS.txt) o della [0.7.10 per Android](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.49/SHA256SUMS.txt). Le release includono anche il manifest firmato e gli inventari dei componenti.

**Firme di sistema.** Il setup Windows è privo di firma Authenticode. I DMG Mac hanno firma ad hoc e sono privi di notarizzazione Apple. Il sistema operativo può mostrare un avviso o bloccare l’apertura. La firma del manifest riguarda il controllo degli aggiornamenti effettuato da MailMind.

## Novità della 0.5.52 per Windows

- **Posta da leggere.** Quando apri una mail, la lettura viene registrata subito. La riga resta al suo posto finché il messaggio rimane selezionato, anche durante un aggiornamento. Puoi rispondere, eliminare o archiviare il messaggio direttamente dall’elenco.
- **Ricerca nella cartella.** Il campo è sempre visibile. Scrivi per filtrare, premi Invio per cercare subito e usa la X per cancellare il testo. Tornando a Posta in arrivo dalla barra laterale ritrovi tutte le mail.
- **Tag e categorie.** La categoria assegnata è visibile nell’elenco. Puoi filtrare dalla barra laterale o usare il pulsante Tag quando la barra è chiusa. Il lettore riconosce con più precisione i messaggi citati nei testi inoltrati.
- **Interfaccia.** Accesso rinnovato, intestazione più compatta e comandi di selezione più chiari. La sezione Da leggere lascia più spazio alle email e nasconde le due schede ridondanti.

[Leggi le note di rilascio](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.52) e [consulta la tabella dei formati supportati](https://www.phcoding.it/mailmind/formati.html).

## Sorgenti e privacy

Scarica i sorgenti della [0.5.52](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.52/MailMind-source-desktop-0.5.52.tar.gz) o della [0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind-source-desktop-0.5.51.tar.gz). Gli archivi automatici *Source code* di GitHub contengono i file di questo repository di distribuzione. Lo sviluppo avviene in un repository privato. Le licenze dei componenti sono incluse nei pacchetti.

Apri **Aiuto → Privacy e trattamento dei dati** per consultare le informazioni sulle funzioni locali e sui servizi facoltativi. Per privacy e sicurezza puoi scrivere a [arato@phaenomena.it](mailto:arato@phaenomena.it).

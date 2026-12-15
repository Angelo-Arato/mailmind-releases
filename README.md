# MailMind

**[Scarica MailMind Desktop 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.51)** · [Novità con schermate](https://www.phcoding.it/mailmind/index.html#novita) · [Tutte le versioni](https://github.com/Angelo-Arato/mailmind-releases/releases)

MailMind riunisce posta, agenda e allegati. Puoi usare l’AI locale e gestire più caselle nello stesso archivio. Questa pagina raccoglie i pacchetti ufficiali distribuiti da **Phaenomena S.r.l. — phCoding Division**.

## Prima installazione

| Piattaforma | Download | Come scegliere |
| --- | --- | --- |
| Windows x64 | [Setup 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind_Setup_x64_0.5.51.exe) | Esegui il file EXE su Windows a 64 bit. |
| Mac Apple Silicon | [DMG arm64 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind_macOS_arm64_0.5.51.dmg) | Chip Apple della serie M, macOS 15 o successivo. |
| Mac Intel | [DMG x64 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind_macOS_x64_0.5.51.dmg) | Processore Intel, macOS 15 o successivo. |
| Linux x64 | [AppImage 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind_Linux_x64_0.5.51.AppImage) | Rendi il file eseguibile e avvialo. |
| Debian amd64 | [Pacchetto .deb 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/mailmind_0.5.51_amd64.deb) | Usa il gestore dei pacchetti del sistema. |

Su Mac, controlla il chip o il processore in **Informazioni su questo Mac**. Apri il DMG corrispondente e trascina **MailMind.app** in **Applicazioni**. Su Linux, per la lettura vocale servono Speech Dispatcher, una voce e un’uscita audio configurati.

Per Android è disponibile [MailMind 0.7.10, build 34](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.49/MailMind-0.7.10-build34-android.apk). La versione iPhone e iPad richiede un invito al gruppo TestFlight interno. [Informazioni sulle app mobili e assistenza](https://www.phcoding.it/mailmind/index.html#download).

## Aggiornare una copia esistente

Su Windows, macOS e Linux AppImage apri **Impostazioni → Aggiornamenti → Controlla ora**. Scarica l’aggiornamento e scegli **Installa e riavvia** quando sei pronto. Per Debian installa il nuovo pacchetto `.deb`. L’archivio della posta e gli allegati personali sono conservati separatamente dall’applicazione. Conserva la cartella dei dati quando sostituisci l’app.

L’aggiornamento integrato verifica il manifest Ed25519 e controlla versione, piattaforma, dimensione e impronta SHA-256. Per i download manuali consulta le [impronte SHA-256 della 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/SHA256SUMS.txt). La release include anche `release-manifest.json`, `release-manifest.sig` e gli inventari dei componenti per piattaforma.

**Firme di sistema.** Il setup Windows è privo di firma Authenticode. I DMG Mac hanno firma ad hoc e sono privi di notarizzazione Apple. Il sistema operativo può mostrare un avviso o bloccare l’apertura. La firma del manifest riguarda il controllo degli aggiornamenti effettuato da MailMind.

## Novità della 0.5.51

- Filtri rapidi, ricerche combinabili e risultati progressivi. Prova `subject:preventivo is:unread has:attachment`.
- Lettore adattivo, raggruppamento per data, selezione con pressione prolungata e annullamento degli spostamenti.
- Menzioni con `@`, destinatari distinti per account, Cc e Ccn mantenuti anche quando i campi sono richiusi.
- Risposte rapide recuperabili, autorizzazioni distinte per le immagini remote e correzioni AI annullabili.
- Anteprima vettoriale dei DWG compatibili anche su Windows x64.

[Leggi le note di rilascio](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.51) e [consulta la tabella dei formati supportati](https://www.phcoding.it/mailmind/formati.html).

## Sorgenti e privacy

Per il codice dell’applicazione scarica **[MailMind-source-desktop-0.5.51.tar.gz](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind-source-desktop-0.5.51.tar.gz)**. Gli archivi automatici *Source code* di GitHub contengono i file di questo repository di distribuzione. Lo sviluppo avviene in un repository privato. Le licenze dei componenti sono incluse nei pacchetti.

Apri **Aiuto → Privacy e trattamento dei dati** per consultare le informazioni sulle funzioni locali e sui servizi facoltativi. Per privacy e sicurezza puoi scrivere a [arato@phaenomena.it](mailto:arato@phaenomena.it).

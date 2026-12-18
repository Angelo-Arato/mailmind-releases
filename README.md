# MailMind

**[Scarica MailMind](#download)** · [Novità illustrate](https://www.phcoding.it/mailmind/index.html#novita) · [Note della 0.5.54](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.54) · [Tutte le versioni](https://github.com/Angelo-Arato/mailmind-releases/releases)

MailMind riunisce posta, agenda e allegati. Puoi usare l’AI locale e gestire più caselle nello stesso archivio. Questa pagina raccoglie i pacchetti ufficiali distribuiti da **Phaenomena S.r.l. — phCoding Division**.

## Download

Aggiornato il 18 dicembre 2026.

| Piattaforma | Pacchetto o canale | Requisiti e installazione |
| --- | --- | --- |
| Windows x64 | [Setup 0.5.54](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.54/MailMind_Setup_x64_0.5.54.exe) | Esegui il file EXE su Windows a 64 bit. |
| Mac Apple Silicon | [DMG arm64 0.5.54 · anteprima](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.54-mac-preview/MailMind_macOS_arm64_0.5.54.dmg) | Chip Apple della serie M, macOS 15 o successivo. Installazione manuale. |
| Mac Intel | [DMG x64 0.5.54 · anteprima](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.54-mac-preview/MailMind_macOS_x64_0.5.54.dmg) | Processore Intel, macOS 15 o successivo. Installazione manuale. |
| Android | [APK 0.7.12 (37)](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.53/MailMind-0.7.12-build37-android.apk) | Installa l’APK firmato anche sopra la versione precedente. |
| iPhone e iPad | [Guida a TestFlight](https://testflight.apple.com/) | Con l’invito del gruppo interno, installa la build disponibile in TestFlight. |
| Linux x64 | [AppImage 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind_Linux_x64_0.5.51.AppImage) | Rendi il file eseguibile e avvialo. |
| Debian amd64 | [Pacchetto .deb 0.5.51](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/mailmind_0.5.51_amd64.deb) | Usa il gestore dei pacchetti del sistema. |

## Aggiornamenti e firme

- **Windows** — Apri **Impostazioni → Aggiornamenti → Controlla ora**, scarica la 0.5.54 e scegli **Installa e riavvia**. MailMind verifica la firma Ed25519 del manifesto, la versione, la piattaforma, la dimensione e l’impronta dell’installer. Il setup è privo di firma Authenticode e Windows può mostrare un avviso.
- **Mac** — L’[anteprima di sviluppo](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.54-mac-preview) ha firma ad hoc, senza Developer ID Application e senza notarizzazione Apple. È esclusa dall’aggiornamento automatico. macOS può bloccare l’apertura o richiedere nuovamente il consenso per il Portachiavi. Verifica il chip in **Informazioni su questo Mac**, chiudi MailMind e scegli il DMG corrispondente. Rimane disponibile la [precedente anteprima per Mac](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.53-mac-preview).
- **iPhone e iPad** — Usa TestFlight con il tuo invito. L’IPA della [release mobile](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.53) è destinato ad App Store Connect e non consente l’installazione diretta.
- **Linux** — La versione disponibile rimane la 0.5.51. Per la lettura vocale servono Speech Dispatcher, una voce e un’uscita audio configurati.

Per i download manuali consulta le impronte SHA-256 per [Windows](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.54/SHA256SUMS.txt), [app mobili](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.53/SHA256SUMS.txt), [anteprima Mac](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.54-mac-preview/SHA256SUMS.txt) e [Linux](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/SHA256SUMS.txt).

## Novità della 0.5.54

- **Dock verticale.** Apri l’ingranaggio della Dock di MailMind e scegli **Orientamento dock → Verticale**. Trascina la presa a puntini per spostarla. MailMind ricorda una posizione per ciascun orientamento.
- **Promemoria dalla posta.** Quando scegli **Da gestire**, imposta una data e, se serve, un’ora. Ritrovi l’impegno in Agenda con il collegamento al messaggio.
- **Scadenze subito visibili.** Alla prima apertura della giornata puoi vedere gli impegni di oggi e quelli scaduti. Dalle notifiche puoi completare più impegni insieme o eliminare soltanto gli avvisi, lasciando gli impegni in Agenda. È stato corretto un problema di sincronizzazione che poteva riproporre attività già completate.
- **PDF e immagini.** L’anteprima e l’editor hanno più spazio per il documento. In **Modifica copia** i PDF si aprono a larghezza pagina. Fai clic su un testo modificabile per correggerlo o trascina un rettangolo per inserire testo e firma. Scegli **Adatta** per vedere il foglio intero. Il file originale resta invariato.
- **Chiedi a Mind.** Il pannello che prima si chiamava Copilot riunisce ricerca, briefing, statistiche, segretario AI e voce. Puoi scegliere un account e aprire i messaggi dai risultati.
- **Lettura della posta.** Durante lo scorrimento MailMind riduce il lavoro sugli elementi fuori vista. La ricerca nella cartella e le anteprime gestiscono meglio i cambi rapidi di messaggio.

[Formati supportati](https://www.phcoding.it/mailmind/formati.html) · [Assistenza per l’installazione](https://www.phcoding.it/mailmind/index.html#richiesta)

## Sorgenti e privacy

Scarica i sorgenti corrispondenti a [Desktop 0.5.54](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.54/MailMind-source-desktop-0.5.54.tar.gz), [Android e iOS 0.7.12 (37)](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.53/MailMind-source-mobile-0.7.12-build37.tar.gz) e [Desktop 0.5.51 per Linux](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.51/MailMind-source-desktop-0.5.51.tar.gz). Gli archivi automatici *Source code* di GitHub contengono i file di questo repository di distribuzione. Lo sviluppo avviene in un repository privato. Le licenze dei componenti sono incluse nei pacchetti.

Apri **Aiuto → Privacy e trattamento dei dati** per consultare le informazioni sulle funzioni locali e sui servizi facoltativi. Per privacy e sicurezza puoi scrivere a [arato@phaenomena.it](mailto:arato@phaenomena.it).

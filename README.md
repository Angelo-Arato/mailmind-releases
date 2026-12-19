# MailMind

**[Scarica MailMind](#download)** · [Orbit](https://www.phcoding.it/mailmind/index.html#orbit) · [Novità illustrate](https://www.phcoding.it/mailmind/index.html#novita) · [Note della 0.5.57](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.57) · [Tutte le versioni](https://github.com/Angelo-Arato/mailmind-releases/releases)

MailMind riunisce posta, agenda e allegati. Puoi usare l’AI locale e gestire più caselle nello stesso archivio. Questa pagina raccoglie i pacchetti ufficiali distribuiti da **Phaenomena S.r.l. — phCoding Division**.

## Download

Aggiornato il 19 dicembre 2026.

| Piattaforma | Pacchetto o canale | Requisiti e installazione |
| --- | --- | --- |
| Windows x64 | [Setup 0.5.57](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.57/MailMind_Setup_x64_0.5.57.exe) | Esegui il file EXE su Windows a 64 bit. |
| Mac Apple Silicon | [DMG arm64 0.5.57 · anteprima](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.57-mac-preview/MailMind_macOS_arm64_0.5.57.dmg) | Chip Apple della serie M, macOS 15 o successivo. Installazione manuale. |
| Mac Intel | [DMG x64 0.5.57 · anteprima](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.57-mac-preview/MailMind_macOS_x64_0.5.57.dmg) | Processore Intel, macOS 15 o successivo. Installazione manuale. |
| Android | [APK 0.7.12 (37)](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.53/MailMind-0.7.12-build37-android.apk) | Installa l’APK firmato anche sopra la versione precedente. |
| iPhone e iPad | [Guida a TestFlight](https://testflight.apple.com/) | Con l’invito del gruppo interno, installa la build disponibile in TestFlight. |
| Linux x64 | [AppImage 0.5.57](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.57/MailMind_Linux_x64_0.5.57.AppImage) | Rendi il file eseguibile e avvialo. |
| Debian amd64 | [Pacchetto .deb 0.5.57](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.57/mailmind_0.5.57_amd64.deb) | Usa il gestore dei pacchetti del sistema. |

## Aggiornamenti e firme

Se su Mac leggi «La nuova versione non ha ancora un installer per questo computer», usa i collegamenti ai DMG qui sopra. Il controllo automatico cerca soltanto le versioni stabili. Prima di sostituire l’app, crea una copia di sicurezza.

- **Windows** — Apri **Impostazioni → Aggiornamenti → Controlla ora**, scarica la 0.5.57 e scegli **Installa e riavvia**. MailMind verifica la firma Ed25519 del manifesto, la versione, la piattaforma, la dimensione e l’impronta dell’installer. Il setup è privo di firma Authenticode e Windows può mostrare un avviso.
- **Mac** — L’[anteprima di sviluppo](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.57-mac-preview) ha firma ad hoc, senza Developer ID Application e senza notarizzazione Apple. È esclusa dall’aggiornamento automatico. macOS può bloccare l’apertura o richiedere nuovamente il consenso per il Portachiavi. Verifica il chip in **Informazioni su questo Mac**, chiudi MailMind e scegli il DMG corrispondente. Rimane disponibile la [precedente anteprima per Mac](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.56-mac-preview).
- **iPhone e iPad** — Usa TestFlight con il tuo invito. L’IPA della [release mobile](https://github.com/Angelo-Arato/mailmind-releases/releases/tag/v0.5.53) è destinato ad App Store Connect e non consente l’installazione diretta.
- **Linux** — Gli aggiornamenti dall’app richiedono una copia AppImage in una cartella personale scrivibile. Per il pacchetto .deb usa il gestore dei pacchetti. Per la lettura vocale servono Speech Dispatcher, una voce e un’uscita audio configurati.

Per i download manuali consulta le impronte SHA-256 per [Windows e Linux](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.57/SHA256SUMS.txt), [app mobili](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.53/SHA256SUMS.txt) e [anteprima Mac](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.57-mac-preview/SHA256SUMS.txt).

## Novità della 0.5.57

- **Frasi esatte.** Scrivi `"Sviluppo di due agenti"` per ritrovare quelle parole consecutive nei messaggi e negli allegati indicizzati. Senza virgolette puoi trovarle anche in ordine diverso. Se usi un archivio condiviso, aggiorna prima il computer principale.
- **Cartelle POP3.** Se il gestore offre anche IMAP, puoi conservare una copia locale delle cartelle selezionate, per esempio Posta inviata e Cestino. MailMind ti avvisa se manca una parte dei messaggi.
- **Anteprime.** Scorri le email e fermati su una riga per due secondi per vedere l’anteprima. La preparazione degli allegati riprende il lavoro già svolto.

## Orbit in MailMind Desktop 0.5.56

Per sapere chi aspetta una risposta, apri **Lavoro → Orbit** oppure scegli **Apri in Orbit** dal menu di un messaggio.

- La **Mappa delle relazioni** mostra le persone da ricontattare e le priorità. Puoi leggere l’email, confrontare le immagini allegate e rispondere.
- La **Timeline** ricostruisce la storia di un contatto, di un’azienda o di un fascicolo. Scegli un evento per aprire il messaggio collegato.
- Nella **Sala Fascicoli** scegli un fascicolo dallo scaffale per ritrovare le conversazioni del progetto. Puoi estendere la ricerca a tutta la posta con un comando esplicito.

[Guarda le tre schermate di Orbit](https://www.phcoding.it/mailmind/index.html#orbit)

### Modifica documento

Sposta e ridimensiona testo, firme e immagini. Puoi memorizzare gli elementi per riutilizzarli e acquisire una firma grafica con la fotocamera. Nelle pagine PDF con oltre 2.000 blocchi di testo modificabili, l’elenco è parziale. Per correggere una voce assente dall’elenco fai clic sul testo nel PDF. Salva una copia per conservare l’originale.

## Mind Radar nella 0.5.55

**Mind Radar** raccoglie in un unico posto le notizie che scegli di seguire. La funzione è facoltativa. Al primo avvio trovi la scelta del profilo in **Posta e interessi**. Se usi già MailMind, apri **Mind Radar → Personalizza**, scegli gli argomenti, attiva la rassegna e salva.

- **Lavoro e tempo libero.** Scegli fra Imprenditore, Professionista, Personale e Lavoro e personale. Puoi tenere separati i bandi per la tua impresa e le novità sui tuoi hobby.
- **Fonti e orari.** Scegli tra 39 argomenti o aggiungi un interesse. Hai a disposizione 40 fonti e puoi indicare altri feed RSS o Atom HTTPS. Per ogni argomento scegli la frequenza e dove ricevere le notifiche.
- **Chiedi a Mind.** Prova «Ogni lunedì alle 8 aggiornami sui finanziamenti per le imprese». Controlla la programmazione proposta e confermala.
- **Dalla notizia all’Agenda.** Ascolta il briefing in Oggi, salva un articolo o condividilo in una bozza. Apri la fonte per verificare requisiti e date prima di creare il promemoria.

MailMind consulta le fonti scelte e filtra i testi sul dispositivo. La selezione dipende dal contenuto dei feed e può essere incompleta. Se MailMind è chiuso, alla riapertura recupera gli orari saltati con un solo controllo.

[Formati supportati](https://www.phcoding.it/mailmind/formati.html) · [Assistenza per l’installazione](https://www.phcoding.it/mailmind/index.html#richiesta)

## Sorgenti e privacy

Scarica i sorgenti corrispondenti a [Desktop 0.5.57](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.57/MailMind-source-desktop-0.5.57.tar.gz) e [Android e iOS 0.7.12 (37)](https://github.com/Angelo-Arato/mailmind-releases/releases/download/v0.5.53/MailMind-source-mobile-0.7.12-build37.tar.gz). Gli archivi automatici *Source code* di GitHub contengono i file di questo repository di distribuzione. Lo sviluppo avviene in un repository privato. Le licenze dei componenti sono incluse nei pacchetti.

Apri **Aiuto → Privacy e trattamento dei dati** per consultare le informazioni sulle funzioni locali e sui servizi facoltativi. Per privacy e sicurezza puoi scrivere a [arato@phaenomena.it](mailto:arato@phaenomena.it).

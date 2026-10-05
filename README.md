# MailMind — installer e aggiornamenti

[Scarica l’ultima versione](https://github.com/Angelo-Arato/mailmind-releases/releases/latest).

Questo repository contiene i pacchetti di installazione ufficiali. Il repository di sviluppo rimane privato.

| Computer | Pacchetto |
| --- | --- |
| Mac con chip Apple (serie M) | `MailMind_macOS_arm64_VERSION.dmg` |
| Mac Intel | `MailMind_macOS_x64_VERSION.dmg` |
| Windows a 64 bit | `MailMind_Setup_x64_VERSION.exe` |

Su Mac apri il DMG e trascina **MailMind.app** in **Applicazioni**. Su Windows apri l’installer e segui la procedura.

Dalla versione **0.5.0**, apri **Impostazioni → Aggiornamenti**. MailMind controlla le nuove versioni ogni giorno e le scarica in background. Scegli **Installa e riavvia** quando vuoi: l’app salva le bozze e attende gli invii in corso. Puoi disattivare il controllo e il download automatici dalla stessa pagina.

Chi usa una versione precedente deve installare manualmente la 0.5.0 una volta. Database, email e allegati personali sono conservati separatamente dall’applicazione.

I pacchetti attuali non hanno notarizzazione Apple o certificato Authenticode Windows: il sistema operativo può mostrare un avviso sullo sviluppatore. Scarica solo da questa pagina. Ogni release include `SHA256SUMS.txt`; l’aggiornamento dall’app verifica automaticamente il file scaricato.

Le licenze delle librerie incluse sono disponibili nell’applicazione.

## Generale

## Ricezione

## Invio

## Notifiche


## Configurazione Generale
* PEC_MAILBOXES_FOLDER: [String] specifica la posizione dei files di configurazione delle mailbox (valore di default ./WEB-INF/)
* PEC_ATTACH_STORE_FOLDER: [String] specifica la cartella dove salvare gli allegati ai messaggi pec inviati (valore di default ./WEB-INF/allegati). ATTENZIONE: non vengono cancellati automaticamente
* PEC_EML_STORE_FOLDER: [String] specifica la cartella dove salvare i file EML nel caso sia attiva l'opzione di archiviazione (valore di default ./WEB-INF/eml). ATTENZIONE: vengono salvati in questa posizione anche quando vengono automaticamente salvati per allegarli  alle email di notifica.
* PEC_FOLDER_IN: [String] nome della sotto-cartella di PEC_EML_STORE_FOLDER per la memorizzazione dei messaggi ricevuti (valore di default IN)
* PEC_FOLDER_OUT: [String] nome della sotto-cartella di PEC_EML_STORE_FOLDER per la memorizzazione dei messaggi inviati (valore di default OUT)

## Protocollo
* PEC_PROTOCOLLO_IMPL: [String|class] specifica la classe Java da utilizzare a run-time come implementazione del protocollo. Se non specificata i messaggi non vengono protocollati. (una classe protocollo base utilizzabile è it.attocchi.jpec.server.protocollo.impl.ProtocolloTest)

## Notifiche
Configurazioni Necessarie per Abilitare l'Invio delle Notifiche:
* PEC_ENABLE_NOTITY_SEND: [true/false] abilita invio delle notifiche (se non abilitato, anche se ci sono notifiche da inviare non vengono inviate.
* PEC_NOTIFICHE_SMTP_SERVER: [String] smtp server da utilizzare per le notifiche
* PEC_NOTIFICHE_SMTP_PORT: [int] porta server smtp
* PEC_NOTIFICHE_SMTP_USERNAME: [String] smtp username
* PEC_NOTIFICHE_SMTP_PASSWORD: [String] smtp password
* PEC_NOTIFICA_INVIO_DESTINATARI: [String] destinatari a cui inviare le notifiche (elenco separato da ,)
* PEC_NOTIFICHE_SENDER_EMAIL: : [String] smtp password

Opzionali:
* PEC_NOTIFICHE_SMTP_SSL: indica se il server smtp necessita di connessione ssl
* PEC_NOTIFICHE_SMTP_SSLNOCHECK: indica se considerare il certificato SSL del server come attendibile (utile in caso di certificati self-signed)
* PEC_NOTIFICHE_SENDER_NAME: specifica il nome visualizzato del mittente

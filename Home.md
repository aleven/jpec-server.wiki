
## Configurazione Generale
* PEC_MAILBOXES_FOLDER (valore di default ./WEB-INF/)
* PEC_ATTACH_STORE_FOLDER (valore di default ./WEB-INF/allegati)
* PEC_EML_STORE_FOLDER (valore di default ./WEB-INF/eml)
* PEC_FOLDER_IN (valore di default IN)
* PEC_FOLDER_OUT (valore di default OUT)

## Protocollo
* PEC_PROTOCOLLO_IMPL

## Notifiche
Configurazioni Necessarie per Abilitare l'Invio delle Notifiche:
Obbligatori:
* PEC_ENABLE_NOTITY_SEND
* PEC_NOTIFICHE_SMTP_SERVER
* PEC_NOTIFICHE_SMTP_PORT
* PEC_NOTIFICHE_SMTP_USERNAME
* PEC_NOTIFICHE_SMTP_PASSWORD
* PEC_NOTIFICA_INVIO_DESTINATARI
* PEC_NOTIFICHE_SENDER_EMAIL

Opzionali:
* PEC_NOTIFICHE_SMTP_SSL

⋅*indica se il server smtp necessita di connessione ssl
* PEC_NOTIFICHE_SMTP_SSLNOCHECK

⋅⋅⋅indica se considerare il certificato SSL del server come attendibile (utile in caso di certificati self-signed)
* PEC_NOTIFICHE_SENDER_NAME

⋅⋅⋅specifica il nome visualizzato del mittente

4. And another item.

⋅⋅⋅You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).

⋅⋅⋅To 
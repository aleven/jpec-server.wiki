##Requisiti per Installazione
###Sever
* Tomcat 7 o successivi
* Java 7 o successivi
* Database Postgres o MySql
* war applicazione

### Dati Mailbox Posta Certificata
* server POP3/IMAP e SMTP per invio e ricezione PEC
* account (username e password)
* se utilizza SSL
* eventuale configurazione IMAP se si vuole monitorare una cartella specifica
* eventuali regole di esclusione messaggi (letti\non letti)

### File System
* cartella di configurazione dove posizionare le configurazioni delle Mailbox (singola o multipla)
* cartalla di lavoro in scrittura per poter salvare allegati\eml che vengono elaborati dal sistema

### Base Dati
* Dati Accesso Postgres o MySQL (username, password, ip del server) (*)

(*) configurare context.xml del .war

## Integrazione GDA
### Servizi Protocollo e Documentale
* IP del server per i servizi (da configurare negli opportuni connettori java) (**)
* username e password per effettuare le richieste REST ai servizi (**)

(**) configurare nel codice java per progetto https://bitbucket.org/comunerivadelgarda/gdapec-protocollo-client

### Dati Mailbox
* id dell’ufficio (SPORTELLO Protocollo == Attribuzione)
* id dell’ufficio (ID UFFICIO passato == Destinatario)

## Configurazione Base del Programma
fare riferimento alla wiki online https://github.com/mattocchi/jpec-server/wiki/Configurazioni-Necessarie
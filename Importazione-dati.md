Per poter avviare e utilizzare il server web di GeoAPI, è necessario importare i dati nei due database:

- MongoDB: contiene i dati ISTAT+CAP dei comuni italiani
- Tile38: contiene due collezioni, una con i poligoni dei limiti amministrativi dei comuni, l'altra con le coordinate geografiche per ciascun comune

## MongoDB

La fonte dei dati è la repository [comuni-json](https://github.com/matteocontrini/comuni-json), mantenuta da un membro di BotFactory.

Scarica il file [comuni.json](https://github.com/matteocontrini/comuni-json/blob/master/comuni.json) ed esegui questo comando per importare i dati nella collezione specificata:

```
mongoimport --uri CONNECTION_STRING --jsonArray --collection COLLECTION "comuni.json"
```

dove `CONNECTION_STRING` è una stringa di connessione di MongoDB, ad esempio `mongodb://localhost/geoapi`, e COLLECTION è il nome della collezione all'interno del database specificato nella stringa di connessione. Non è necessario creare la collezione manualmente, né definire indici, che verranno creati in automatico dall'applicazione.

È consigliato dare un nome unico alla collezione, in modo che in caso di aggiornamenti dei dati in futuro sarà possibile importare i dati in un'altra collezione. Ad esempio: `comuni201709` se i dati sono stati importati a settembre 2017.
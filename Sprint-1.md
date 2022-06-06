# SPRINT 1

Per ulteriori informazioni fare riferimento al documento 'tomasel/IS_Univents/documentation/document/Progetto_IS_UNiVENTS_5.pdf'

|  User story    |   Needed   |   Importance   |   Estimate   |  Who | Status |
| ---- | ---- | ---- | ---- | ---- |---|
|  logout    |   API , Database utenti, page view   |   10   |  3    |  |  0%
|   login   |   API , Database utenti  |   15   |   3   |RED-PAND4|15%
|   visiona evento   |   API, Database, some data, page view   |   17   |  6    |DAVIPASE,RED-PAND4|100%
|   visualizza eventi esterni   |   API, Database eventi, some data, page view   |  20    |   6   |RED-PAND4, DAVIPASE|100%
| visualizza eventi interni | API, Database università, some data, page view | 25| 5|RED-PAND4, DAVIPASE|100%
|Crea evento|API, Database eventi, some data, page view| 30 |5|DAVIPASE,RED-PAND4|100%


# API v1
/api/v1/eventi  

GET ->  restituisce un array della struttura (id, titolo) di tutti gli eventi presenti nel database (errore sulla funzione map, work in progress)

POST ->  inserire un evento nel database

/api/v1/eventi/:id

GET -> restituire l'evento passato


/api/v1/eventi/:id

GET ->  restituisce le informazioni relative all'evento passato

DELETE -> cancella l'evento dal database

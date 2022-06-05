# SPRINT 2

Per ulteriori informazioni fare riferimento al documento 'tomasel/IS_Univents/documentation/document/Progetto_IS_UNiVENTS_6.pdf'

|  User story    |   Needed   |   Importance   |   Estimate   |  Who | Status |
| ---- | ---- | ---- | ---- | ---- |---|
|autenticazione | API, Database| 15| 25 | |0%
|  cancella evento    |   API , Database, page view   |   40   |  10    | RED-PAND4, |  50%
|   aggiungi evento a preferiti   |   API , Database, frontend  |   60   |   25   |RED-PAND4, DAVIPASE |80%
|   visualizza eventi preferiti   |   API, Database, page view   |   50   |  15    |DAVIPASE,RED-PAND4|80%
|   filtra eventi   |   API, Database eventi, page view   |  100    |  15  |RED-PAND4, DAVIPASE|80%



# API v2




/api/v1/eventi/titolo/:filter_title

PUT ->restituisce tutti gli eventi con quel titolo

/api/v1/eventi/data/:filter_date

PUT ->restituisce tutti gli eventi in quel giorno
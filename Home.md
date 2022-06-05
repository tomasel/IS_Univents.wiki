Welcome to the IS_Univents wiki!

# General

### Done
Lorem Ipsum dolorem

### Nested folder
```bash
IS_Univents
├── README.md
├── app.js
├── bin
├── documentation
│   ├── diagrams
│   ├── document
│   └── mockups
├── node_modules
├── package-lock.json
├── package.json
├── password.txt
├── public
│   ├── images
│   │   ├── favicon.ico
│   │   ├── sigillo_universita
│   │   └── univents_logo
│   ├── javascripts
│   │   ├── authentication.js
│   │   └── login.js
│   ├── models
│   │   ├── evento.js
│   │   └── utente.js
│   └── stylesheets
│       └── style.css
├── routes
│   ├── comunita_studenti.js
│   ├── eventi.js
│   ├── home.js
│   ├── impostazioni.js
│   ├── login.js
│   ├── site.js
│   └── universita.js
└── views
    ├── comunita_studenti
    │   ├── crea_evento.ejs
    │   ├── creazione_accettata.ejs
    │   ├── creazione_rifiutata_undefined.ejs
    │   ├── creazione_rifiutata_vietato.ejs
    │   ├── index.ejs
    │   ├── parole_vietate.txt
    │   └── visualizza_evento.ejs
    ├── error.ejs
    ├── favicon.ico
    ├── footer.ejs
    ├── header.ejs
    ├── home
    │   └── index.ejs
    ├── impostazioni
    │   └── index.ejs
    ├── index.ejs
    ├── login
    │   └── index.ejs
    └── universita
        ├── edificio.ejs
        └── index.ejs
```


### Using

|Necessity |Services|
|--|--|
|Database | MongoDB|
|Engine| Node.js|
|Framework| Express|
|Frontend | ?|
|API|Postman|
|Deployment| Heroku|




# SPRINT 1
|  User story    |   Needed   |   Importance   |   Estimate   |  Who | Status |
| ---- | ---- | ---- | ---- | ---- |---|
|  logout    |   API , Database utenti, page view   |   10   |  3    |  |  0%
|   login   |   API , Database utenti  |   15   |   3   |RED-PAND4|15%
|   visiona evento   |   API, Database, some data, page view   |   17   |  6    |DAVIPASE|100%
|   visualizza eventi esterni   |   API, Database eventi, some data, page view   |  20    |   6   |RED-PAND4|15%
| visualizza eventi interni | API, Database università, some data, page view | 25| 5|RED-PAND4|15%
|Crea evento|API, Database eventi, some data, page view| 30 |5|DAVIPASE|100%


# API v1
/api/v1/eventi  

GET ->  restituisce un array della struttura (id, titolo) di tutti gli eventi presenti nel database (errore sulla funzione map, work in progress)

POST ->  inserire un evento nel database

/api/v1/eventi/:id

GET -> restituire l'evento passato

/api/v1/eventi/titolo/:filter_title

PUT ->restituisce tutti gli eventi con quel titolo

/api/v1/eventi/data/:filter_date

PUT ->restituisce tutti gli eventi in quel giorno

/api/v1/eventi/:id?userId=<> 

GET ->  restituisce le informazioni relative all'evento passato

DELETE -> cancella l'evento dal database



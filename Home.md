Welcome to the IS_Univents wiki!

# General

### Done
Abbiamo deciso di prioritizzare la funzionalità di base di ogni feature. In generale, per essere considerata completa, una feature:

● se lo richiede, deve interfacciarsi correttamente con il database

● deve ritornare all’utente il risultato atteso, ma non
necessariamente nella sua forma (grafica) finale (esempio: è
sufficiente un messaggio di conferma)

● deve poter gestire i principali casi limite che potrebbero creare
le maggiori problematiche durante l’utilizzo del servizio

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





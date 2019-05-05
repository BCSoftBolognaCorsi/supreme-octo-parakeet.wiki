# Appunti Angular

Prerequisiti

* Installazione node.js / npm
* Installazione Angular Cli (https://cli.angular.io/) npm install -g @angular/cli
* Installazione editor (es: Visual Studio Code)
* json server https://github.com/typicode/json-server
* (Opzionale) git bash

Riferimenti
* https://angular.io/

Lezione 1 - Introduzione ad Angular  
* Cos'è Angular?
* Concetti chiave: Moduli, Componenti, Templates, Servizi 
* Creazione del primo progetto: HelloAngular
* Struttura di un progetto Angular

Lezione 2 - Introduzione a Typescript

Lezione 3 - Direttive ngIf, ngFor, ngSwitch, ngContainer

Lezione 4 - Routing

***



### Lezione 1
**Cos'è Angular?**

> Angular 2+ (o semplicemente Angular) è una piattaforma[1] open source per lo sviluppo di applicazioni web con licenza MIT[2], evoluzione di AngularJS. Sviluppato principalmente da Google, la sua prima release è avvenuta il 14 settembre 2016[3].

Angular consente lo sviluppo di diverse categorie di applicazioni web (progressive web application, single page application che seguono la filosofia 'mobile first'). Angular è scritto in Typescript, un super set del linguaggio Javascript. Le applicazioni Angular sono tipicamente applicazioni 'reattive' basate su meccanismi di aggiornamento dei contenuti in modalità asincrona.

**Concetti Chiave**

Angular consente di raggruppare il codice in diverse unità funzionali, dette Moduli. Ogni modulo contiene una serie di componenti e servizi. Un componente definisce un template html ed uno strato di logica che agisce sui dati del modello tipicamente in funzione di eventi. Il componente consente di disaccoppiare la rappresentazione grafica (template) dal comportamento (logica funzionale). I servizi offrono funzionalità di accesso in lettura, scrittura dei dati e utilities condivise per tutti i componenti. I componenti, per utilizzare i servizi, li iniettano (tramite dependency injection) nel proprio costruttore.

**Moduli**: 

**Componenti**:
I components permettono di visualizzare i dati dell’applicazione all’ utente controllando una porzione di schermo visibile (DOM) chiamata “view”.
Un Component è formato da una classe che contiene i dati e la logica ad essi associati. 
Attraverso i metadati definiti dal @Component decorator è associato ad un template HTML che definisce la view da visualizzare

**Template**


**Creazione del primo progetto: HelloAngular**

Angular Cli consente l'inizializzazione di un progetto completo out-of-the-box.

`ng new <nome_progetto>` 

**Struttura di un progetto Angular**

[Struttura di un Progetto Angular](https://angular.io/guide/file-structure#project-folders-for-additional-apps-and-libraries)


# Appunti Angular

Prerequisiti

* Installazione node.js / npm
* Installazione Angular Cli (https://cli.angular.io/) npm install -g @angular/cli
* Installazione Typescript npm install -g typescript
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

Lezione 2 - Direttive ngIf, ngFor, ngSwitch, ngContainer

Lezione 3 - Routing


***



### Lezione 1
**Cos'è Angular?**

> Angular 2+ (o semplicemente Angular) è una piattaforma[1] open source per lo sviluppo di applicazioni web con licenza MIT[2], evoluzione di AngularJS. Sviluppato principalmente da Google, la sua prima release è avvenuta il 14 settembre 2016[3].

Angular consente lo sviluppo di diverse categorie di applicazioni web (progressive web application, single page application che seguono la filosofia 'mobile first'). Angular è scritto in Typescript, un super set del linguaggio Javascript. Le applicazioni Angular sono tipicamente applicazioni 'reattive' basate su meccanismi di aggiornamento dei contenuti in modalità asincrona.

**Concetti Chiave**

Angular consente di raggruppare il codice in diverse unità funzionali, dette Moduli. Ogni modulo contiene una serie di componenti e servizi. Un componente definisce un template html ed uno strato di logica che agisce sui dati del modello tipicamente in funzione di eventi. Il componente consente di disaccoppiare la rappresentazione grafica (template) dal comportamento (logica funzionale). I servizi offrono funzionalità di accesso in lettura, scrittura dei dati e utilities condivise per tutti i componenti. I componenti, per utilizzare i servizi, li iniettano (tramite dependency injection) nel proprio costruttore.

Angular Vs Jquery

Jquery fornisce strumenti per la manipolazione diretta del DOM. Angular è più focalizzato su una descrizione dichiarativa dei dati che vengono associati ad elementi del DOM attraverso un processo chiamato data binding.

**Moduli**: 
NgModules fungono da contenitori di componenti, service providers, e tutto il codice accomunato da un certo dominio, workflow o features strettamente legate. Ogni app Angular ha almeno un NgModule chiamato “root module” (per convenzione è chiamato AppModule) che definisce come effettuare il “bootstrap” dell’applicazione (quali componenti “root” inserire all’interno della pagina). Un modulo può importare ed esportare funzionalità da/verso altri moduli

Un modulo in Angular è definito attraverso una classe decorata con il decorator @NgModule. Il decorator prende come parametro un oggetto che descrive i metadati del modulo:

* Declarations: le componenti, servizi, etc contenuti nel modulo
* Exports: i componenti da esportare
* Imports: I moduli le cui classi esportate sono necessarie ai componenti del modulo
* Providers: service providers esportati dal modulo 

**Componenti**:
I components permettono di visualizzare i dati dell’applicazione all’ utente controllando una porzione di schermo visibile (DOM) chiamata “view”.
Un Component è formato da una classe che contiene i dati e la logica ad essi associati. 
Attraverso i metadati definiti dal @Component decorator è associato ad un template HTML che definisce la view da visualizzare

**Template**:
Contiene la logica di markup necessaria a presentare i dati all’utente

**Decorator**:
Angular utilizza i decoratori per “annotare” una classe, un metodo o delle property e aggiungere metadati e features aggiuntive a run-time.

**Creazione del primo progetto: HelloAngular**

Angular Cli consente l'inizializzazione di un progetto completo out-of-the-box.

`ng new <nome_progetto>` 

**Struttura di un progetto Angular**

[Struttura di un Progetto Angular](https://angular.io/guide/file-structure#project-folders-for-additional-apps-and-libraries)


# INSTALLAZIONE IN SUBDIRECTORY

## PRE REQUISITI
PHP 8.2
APACHE
MYSQL

## PROCEDURA

* Eseguire un clone del progetto Forkato
* Andare da linea di comando dentro la root del progetto e lanciare: `composer install`
* Rinominare: `.env.example` in: `.env`
* Personalizzare il file secondo le proprie esigenze di sistema
* Andare su: app/Config/App.php ed eliminare il reindirizzamento forzato al protocollo SSL: public `bool $forceGlobalSecureRequests = false;`
* lanciare da linea di comando: `npm install` e a seguire `npm run dev` per compilare sia il frontend del portale sia vite.

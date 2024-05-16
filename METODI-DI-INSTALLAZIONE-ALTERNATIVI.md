# INSTALLAZIONE IN SUBDIRECTORY

## PRE REQUISITI
PHP 8.2
APACHE
MYSQL

## PROCEDURA

* Eseguire un clone del progetto Forkato
* Andare da linea di comando dentro la root del progetto e lanciare: `composer install`
* Rinominare: `.env.example` in: `.env` se siete in ambiente locale e avete bisogno del debug ricordatevi di aggiungere la stringa: `CI_ENVIRONMENT = development` non presente nel file di example
* Personalizzare il file secondo le proprie esigenze di sistema
* Andare su: app/Config/App.php ed eliminare il reindirizzamento forzato al protocollo SSL: public `bool $forceGlobalSecureRequests = false;`
* lanciare da linea di comando: `npm install` e a seguire `npm run dev` per compilare sia il frontend del portale sia vite.
* se non dovesse funzionare assicuratevi di avere il node almeno alla versione: 22.2.0 altrimenti aggiornatelo: `nvm install v22.2.0`
* lanciare il comando: npm run build per compilare i file
* se avete già un DB di una versione del software stabile ricordatevi di lanciare eventuali migrazioni: `php spark migrate` in caso contrario eseguite l'intera procedura di creazione DB o semplicemente usate lo script di installazione seguendo le linee guida della documentazione del software.
* Nella root del progetto creare un file .htaccess con il seguente contenuto:


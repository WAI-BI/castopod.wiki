`vendor/bin/phpunit --no-coverage`

Ricordarsi ovviamente di creare e personalizzare il file di configurazione di phpunit:

`phpunit.xml`

Lanciare il comando composer per vedere se tutto è corretto a livello formale: 

`composer style`

Lanciare il correttore del codice automatico alla ricerca di possibile BUG:

`vendor/bin/phpstan analyse --ansi`
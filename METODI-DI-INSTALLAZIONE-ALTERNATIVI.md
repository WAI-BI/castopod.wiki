# INSTALLAZIONE IN SUBDIRECTORY

## PRE REQUISITI
* PHP 8.2 con memory_limit impostato su 600M
* APACHE
* MYSQL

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

`DirectoryIndex index.php`
`Options -Indexes`

`RewriteEngine On`

`# Unconditionally rewrite everything to the "public" subdirectory`
`RewriteRule (.*) public/ [L]`
* modificate il file di configurazione di Vite per renderlo compatibile con installazione in subdirectory: app/Libraries/Vite/Config/Vite.php
* modificate le logiche di Vite per farle funzionare tramite URL assolute e non relative: app/Libraries/Vite/Vite.php

Esempio di modifica al file di configurazione di Vite.php

```PHP
<?php

declare(strict_types=1);

namespace Vite\Config;

use CodeIgniter\Config\BaseConfig;

class Vite extends BaseConfig
{
    public string $environment = 'production';

    public string $baseUrl = 'http://localhost/castopod/';

    public string $assetsRoot = 'assets';

    public string $manifestFile = '.vite/manifest.json';

    public string $manifestCSSFile = 'manifest-css.json';
}
```

Esempio di modifica al file Vite.php

```PHP
<?php

declare(strict_types=1);

namespace Vite;

use ErrorException;

class Vite
{
    /**
     * @var array<string, mixed>|null
     */
    protected ?array $manifestData = null;

    /**
     * @var array<string, mixed>|null
     */
    protected ?array $manifestCSSData = null;

    public function asset(string $path, string $type): string
    {
        if (config('Vite')->environment !== 'production') {
            return $this->loadDev($path, $type);
        }

        return $this->loadProd($path, $type);
    }

    private function loadDev(string $path, string $type): string
    {
        return $this->getHtmlTag(config('Vite') ->baseUrl . config('Vite')->assetsRoot . "/{$path}", $type);
    }

    private function loadProd(string $path, string $type): string
    {
        if ($this->manifestData === null) {
            $cacheName = 'vite-manifest';
            if (! ($cachedManifest = cache($cacheName))) {
                $manifestPath = config('Vite') ->baseUrl .
                    config('Vite') ->assetsRoot . '/' . config('Vite')
                    ->manifestFile;
                try {
                    if (($manifestContents = file_get_contents($manifestPath)) !== false) {
                        $cachedManifest = json_decode($manifestContents, true);
                        cache()
                            ->save($cacheName, $cachedManifest, DECADE);
                    }
                } catch (ErrorException) {
                    // ERROR when retrieving the manifest file
                    die("Could not load manifest: <strong>{$manifestPath}</strong> file not found!");
                }
            }

            $this->manifestData = $cachedManifest;
        }

        $html = '';
        if (array_key_exists($path, $this->manifestData)) {
            $manifestElement = $this->manifestData[$path];

            // import css dependencies if any
            if (array_key_exists('css', $manifestElement)) {
                foreach ($manifestElement['css'] as $cssFile) {
                    $html .= $this->getHtmlTag(config('Vite') ->baseUrl .'/' . config('Vite')->assetsRoot . '/' . $cssFile, 'css');
                }
            }

            // import dependencies first for faster js loading
            if (array_key_exists('imports', $manifestElement)) {
                foreach ($manifestElement['imports'] as $importPath) {
                    if (array_key_exists($importPath, $this->manifestData)) {
                        // import css dependencies if any
                        if (array_key_exists('css', $this->manifestData[$importPath])) {
                            foreach ($this->manifestData[$importPath]['css'] as $cssFile) {
                                $html .= $this->getHtmlTag(
                                    config('Vite') ->baseUrl .'/' . config('Vite')->assetsRoot . '/' . $cssFile,
                                    'css'
                                );
                            }
                        }

                        $html .= $this->getHtmlTag(
                            config('Vite') ->baseUrl . '/' . config('Vite')->assetsRoot . '/' . $this->manifestData[$importPath]['file'],
                            'js'
                        );
                    }
                }
            }

            $html .= $this->getHtmlTag(config('Vite') ->baseUrl . '/' . config('Vite')->assetsRoot . '/' . $manifestElement['file'], $type);
        }

        return $html;
    }

    private function getHtmlTag(string $assetUrl, string $type): string
    {
        return match ($type) {
            'css' => <<<HTML
                <link rel="stylesheet" href="{$assetUrl}"/>
            HTML
            ,
            'js' => <<<HTML
                    <script type="module" src="{$assetUrl}"></script>
                HTML
            ,
            default => '',
        };
    }
}
```

Esempio di file .env modificato per lo sviluppo in locale:

```
#--------------------------------------------------------------------
# Example Environment Configuration file
# 
# This file can be used as a starting point for
# your Castopod instance settings.
#
# For manual configuration:
#   - copy this file's contents to a file named `.env`
#   - replace all the default settings with your values
#   - go to `/cp-install` to complete installation
#--------------------------------------------------------------------

CI_ENVIRONMENT = development

#--------------------------------------------------------------------
# Instance configuration
#--------------------------------------------------------------------
app.baseURL="http://localhost/castopod/"
media.baseURL="http://localhost/castopod/public/"
admin.gateway="cp-admin"
auth.gateway="cp-auth"
analytics.salt="RANDOM_STRING_OF_64_CHARACTERS"

#--------------------------------------------------------------------
# Database configuration
#--------------------------------------------------------------------
database.default.hostname="localhost"
database.default.database="castopod"
database.default.username="root"
database.default.password="root"
database.default.DBPrefix="cp_"

#--------------------------------------------------------------------
# Email configuration
#--------------------------------------------------------------------
# email.fromEmail="your_email_address"
# email.SMTPHost="your_smtp_host"
# email.SMTPUser="your_smtp_user"
# email.SMTPPass="your_smtp_password"

#--------------------------------------------------------------------
# Cache configuration (advanced)
#
# Keep as is if you don't know what this means
#--------------------------------------------------------------------
cache.handler="file"

# Redis configuration
#--------------------------------------------------------------------
# cache.handler="redis"
# cache.redis.host="127.0.0.1"
# cache.redis.password=null
# cache.redis.port=6379
# cache.redis.database=0

#--------------------------------------------------------------------
# S3 configuration
#--------------------------------------------------------------------
# media.fileManager="s3"
# media.s3.endpoint="your_s3_host"
# media.s3.key="your_s3_key"
# media.s3.secret="your_s3_secret"
# media.s3.region="your_s3_region"

#--------------------------------------------------------------------
# REST API configuration
#--------------------------------------------------------------------
# restapi.enabled=true
# restapi.basicAuthUsername=castopod
# restapi.basicAuthPassword=password
# restapi.basicAuth=true
```

* Nella cartella public potrebbero mancare anche le cartelle images e icons in questo caso prenderle dal pacchetto zip in allegato:

[public.zip](https://github.com/WAI-BI/castopod/files/15332536/public.zip)

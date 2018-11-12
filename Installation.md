# Installation et environement

Déscription de tous les pas:

## 1. Installation de xampp
## 2. Création du projet
Ouvrir un command prompt et aller sous htdocs de xampp

`C:\xampp\htdocs>composer create-project laravel/laravel ApiGMA`

## 3. Mise en place de github
Aller sur le site github et créer le répertoire

Ouvrir le github cmd prompt et aller sur le repertoire

cd `C:\xampp\htdocs\ApiGMA`

`git init`

`git commit -m "Initial"`

`git remote add origin https://github.com/sredorta/ApiGMA.git`

En suite, ouvrir le répertoire dans Visual Studio Code and faire un commit et un push

Copier le répertoire kubiikslib adans app/ 

Effaçer le répertoire .git pouvant éxister.

Finalement, aller au shell git et éxécuter `git add kubiikslib`

Dans le shell executer: `composer install` et `composer dump-autoload`

Dans le composer.json du project modifier:
`        "classmap": [`
            `"database/seeds",`
            `"database/factories",`
            **`"app/kubiikslib"`**
        `],`
Mettre a jour le fichier /config/app.php

        `Illuminate\Validation\ValidationServiceProvider::class,`
        `Illuminate\View\ViewServiceProvider::class,`
        `Tymon\JWTAuth\Providers\JWTAuthServiceProvider::class,`

        `'Validator' => Illuminate\Support\Facades\Validator::class,`
        `'View' => Illuminate\Support\Facades\View::class,`
        `'JWTAuth' => Tymon\JWTAuth\Facades\JWTAuth::class,`
        `'JWTFactory' => Tymon\JWTAuth\Facades\JWTFactory::class,`

Executer sur le command line : `php artisan jwt:generate`
***
*test



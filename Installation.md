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

## 4. JWT installation
Rajouter sur le composer.json la dependance the tymon/jwt-auth:

` composer.json`
     `"require": {`
         `"php": ">=7.0.0",`
         `"fideloper/proxy": "~3.3",`
         `"laravel/framework": "5.5.*",`
         `"laravel/tinker": "~1.0",`
         `"tymon/jwt-auth": "0.5.*"`

Suivre les etapes comme dans:
[jwt installation](https://github.com/tymondesigns/jwt-auth/wiki/Installation)

Executer sur le command line : `php artisan jwt:generate` et copier la clef sous .env


### Changer default User to Account:

  `config/auth.php`
    `'providers' => [`
        `'users' => [`
            `'driver' => 'eloquent',`
            `'model' => App\Account::class,`
        `],`

`   config/jwt.php`
  `'user' => 'App\Account',`

Changer le default User to Account:

`Account.php`

**`use Illuminate\Foundation\Auth\User as Authenticatable;`**

**`class Account extends Authenticatable`**

`{`

## 5. Language translations
Follow the instructions from: [caouecs package](https://github.com/caouecs/Laravel-lang)

## 6. Enable CORS
Follow the instructions from : [cors package](https://github.com/barryvdh/laravel-cors)

## 5. Image handling
Follow the instructions from : [Image package](http://image.intervention.io/getting_started/installation)
***
*test



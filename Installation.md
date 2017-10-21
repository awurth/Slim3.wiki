## Create project using Composer
``` bash
$ composer create-project awurth/slim-base [project-name]
```

Composer will ask you to provide some information for the database connection, that will be stored in `app/config/parameters.yml`. This file is ignored by Git so all developers working on the project can have their own configuration.

## Download client-side libraries
``` bash
$ npm install
```
This will install Gulp dependencies, and Semantic UI in `public/assets/lib/semantic/`.

## Gulp
This boilerplate uses Gulp to manage assets. The CSS and Javascript files are located in `src/*/Resources/assets/`, so you have to use Gulp after creating your project to generate the minified files in `public/assets/`, which will be ignored by Git.

### Install Gulp
You can install Gulp globally on your system with the following command if you haven't done it yet
``` bash
$ npm install -g gulp-cli
```

### Generate assets
If you just want to generate the default CSS and JS that comes with this skeleton, run the following command
``` bash
$ gulp build
```

If you want to run a watcher and begin coding, just run
``` bash
$ gulp
```

## Setup cache files permissions
The boilerplate uses a cache system for Twig templates and the Monolog library for logging, so you have to make sure that PHP has write permissions on the `var/cache/` and `var/logs/` directories.

## Update your database schema
During the installation, Composer asked you the name of your database, so make sure you have created a database with the name you provided. Then you can create the tables by running this command
``` bash
$ php bin/console db
```

If you're using [Oh My Zsh](https://github.com/robbyrussell/oh-my-zsh), you can install the symfony2 plugin, which provides an alias and autocompletion:
``` bash
# Without Symfony2 plugin
$ php bin/console db

# With Symfony2 plugin
$ sf db
```

## Check the installation
Open your project in a browser and navigate to the `public/` folder to view the production environment.
Go to `public/dev/` to use the development environment (displays errors details). The page should look like this:

![Slim Base Homepage](https://github.com/awurth/slim-base/blob/master/home.png)
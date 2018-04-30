# Proyecto MDW-AGIL-PRACTICA. Tecnología PHP

#### Back-end y Fron-end con Tecnologías de Código Abierto (PHP). [Máster en Ingeniería Web por la U.P.M.](http://miw.etsisi.upm.es)
Este proyecto es la práctica de MDW AGIL desarrollada de forma colaborativa con el grupo.


Una empresa hotelera desea revolucionar el alquiler de habitaciones de hotel mediante la oferta de habitaciones por horas. Para ello, desea realizar una aplicación web para la gestión de la disponibilidad y de las reservas online de las habitaciones. Para alcanzar este objetivo, ha encomendado a los profesores de Metodologías de Desarrollo Web verificar el avance del proyecto e interactuar con los equipos de desarrollo de la ETSISI.

## Tecnologías
* `Php symfony`
* `Mysql`

## Herramienta
* `PhpStrom`
* `Xampp`

## Códigos de estado de respuesta HTTP
* [http status codes](https://developer.mozilla.org/es/docs/Web/HTTP/Status)

## Ecosistema
### Github
Se utilizará un flujo de trabajo ramificado (_Git Workflow_). Una rama por **Historia**, con aportaciones frecuentes a _develop_, y dividido por tareas.  

#### Proceso de subida de nuevo código:
> 1. Sincronizar la rama **develop** con la remota (**origin/develop**): 
>     * `>git checkout develop`
>     * `>git pull origin develop`
> 1. Si fuera necesario, actualizar la rama _issue_ con los últimos cambios de _develop_:   
>     * `>git checkout issue`  
>     * `>git merge develop --no-ff`
> 1. Lanzar todos los test y asegurarse que no hay errores
> 1. Actualizar _develop_ con los nuevos cambios de mi rama (**repetir los pasos 2 y 3**):  
>      * `>git checkout develop`   
>      * `>git merge issue --no-ff`
> 1. Subir la rama _develop_ al remoto: 
>      * `>git push origin develop`   
> 1. Activar la rama _issue_ para seguir con el desarrollo y subirla al remoto:   
>      * `>git checkout issue`   
>      * `>git push origin issue`   
### Lista de Comandos frecuentes
> 1. Symfony ver version 
>      * `>php bin/console --version`
>      * `>php bin/console debug:router`
> 1. Composer
>      * `>composer install `
>      * `>composer update`
> 1. Server Symfony 
>      * `>php bin/console server:run`

> 1. Doctrine 
>      * `>php bin/console doctrine:cache:clear`
>      * `>php bin/console doctrine:cache:clear-collection-region`
>      * `>php bin/console doctrine:cache:clear-entity-region`
>      * `>php bin/console doctrine:cache:clear-metadata`
>      * `>php bin/console doctrine:cache:clear-query`
>      * `>php bin/console doctrine:cache:clear-query-region`
>      * `>php bin/console doctrine:cache:clear-result`
>      * `>php bin/console doctrine:cache:contains`
>      * `>php bin/console doctrine:cache:delete`
>      * `>php bin/console doctrine:cache:flush`
>      * `>php bin/console doctrine:cache:stats`
>      * `>php bin/console doctrine:database:create`
>      * `>php bin/console doctrine:database:drop`
>      * `>php bin/console doctrine:database:import`
>      * `>php bin/console doctrine:ensure-production-settings`
>      * `>php bin/console doctrine:generate:crud`
>      * `>php bin/console doctrine:generate:entities`
>      * `>php bin/console doctrine:generate:entity`
>      * `>php bin/console doctrine:generate:form`
>      * `>php bin/console doctrine:mapping:convert`
>      * `>php bin/console doctrine:mapping:import`
>      * `>php bin/console doctrine:mapping:info`
>      * `>php bin/console doctrine:query:dql`
>      * `>php bin/console doctrine:query:sql`
>      * `>php bin/console doctrine:schema:create`
>      * `>php bin/console doctrine:schema:drop`
>      * `>php bin/console doctrine:schema:update`
>      * `>php bin/console doctrine:schema:validate`
>      * `>php bin/console generate:doctrine:crud`
>      * `>php bin/console generate:doctrine:entity`
>      * `>php bin/console generate:doctrine:form`

## Organización de test
> 1. [Tipos de PRuebas](http://www.javiergarzas.com/2014/07/tipos-de-pruebas-10-min.html)
> 1. [Pruebas Unitarias/Integrales/Funcionales](http://www.memoriasdeunaprendiz.com/symfony/6-pruebas-unitarias-
funcionales-phpunit/)
>     * `> composer require phpunit/phpunit`
>     * `> \bin\phpunit users –repeat 20`
>     * `> \bin\phpunit --group users`
>     * `> \bin\phpunit --group users –testdox`



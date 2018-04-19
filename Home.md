# Proyecto TPV. Tecnología PHP

#### Back-end y Fron-end con Tecnologías de Código Abierto (PHP). [Máster en Ingeniería Web por la U.P.M.](http://miw.etsisi.upm.es)
Este proyecto es la práctica de MDW AGIL desarrollada de forma colaborativa con el grupo.

Un **T**erminal **P**unto de **V**enta es un sistema informático que gestiona el proceso de venta mediante una interfaz accesible para los clientes para la reserva de habitaciones.

Una empresa hotelera desea revolucionar el alquiler de habitaciones de hotel mediante la oferta de habitaciones por horas. Para ello, desea realizar una aplicación web para la gestión de la disponibilidad y de las reservas online de las habitaciones. Para alcanzar este objetivo, ha encomendado a los profesores de Metodologías de Desarrollo Web verificar el avance del proyecto e interactuar con los equipos de desarrollo de la ETSISI.

## Tecnologías
* `Php symfony`
* `Mysql`

## Herramienta
* `PhpStrom`
* `Xampp`

## Ecosistema
### Github
Se utilizará un flujo de trabajo ramificado (_Git Workflow_). Una rama por **Historia**, con aportaciones frecuentes a _develop_, y dividido por tareas.  

#### Proceso de subida de nuevo código:
> 1. Comprobar el [Travis-CI](https://travis-ci.org/miw-upm/betca-tpv-spring/builds) del proyecto y ver que todos los test son correctos en develop. [![Build Status](https://travis-ci.org/miw-upm/betca-tpv-spring.svg?branch=develop)](https://travis-ci.org/miw-upm/betca-tpv-spring)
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
> 1. Composer
>      * `>Composer install 
>      * `>Composer update
> 1. Server Symfony 
>      * `>php bin/console server:run
> 1. Doctrine 
>      * `>php bin/console doctrine:cache:clear
>      * `>php bin/console doctrine:cache:clear-collection-region
>      * `>php bin/console doctrine:cache:clear-entity-region
>      * `>php bin/console doctrine:cache:clear-metadata
>      * `>php bin/console doctrine:cache:clear-query
>      * `>php bin/console doctrine:cache:clear-query-region
>      * `>php bin/console doctrine:cache:clear-result
>      * `>php bin/console doctrine:cache:contains
>      * `>php bin/console doctrine:cache:delete
>      * `>php bin/console doctrine:cache:flush
>      * `>php bin/console doctrine:cache:stats
>      * `>php bin/console doctrine:database:create
>      * `>php bin/console doctrine:database:drop
>      * `>php bin/console doctrine:database:import
>      * `>php bin/console doctrine:ensure-production-settings
>      * `>php bin/console doctrine:generate:crud
>      * `>php bin/console doctrine:generate:entities
>      * `>php bin/console doctrine:generate:entity
>      * `>php bin/console doctrine:generate:form
>      * `>php bin/console doctrine:mapping:convert
>      * `>php bin/console doctrine:mapping:import
>      * `>php bin/console doctrine:mapping:info
>      * `>php bin/console doctrine:query:dql
>      * `>php bin/console doctrine:query:sql
>      * `>php bin/console doctrine:schema:create
>      * `>php bin/console doctrine:schema:drop
>      * `>php bin/console doctrine:schema:update
>      * `>php bin/console doctrine:schema:validate
>      * `>php bin/console generate:doctrine:crud
>      * `>php bin/console generate:doctrine:entity
>      * `>php bin/console generate:doctrine:form

### Travis-CI
Integración continua con **Travis-CI**. Se despliega para pruebas con el servicio de BD de mongodb y ejecución secuencial de los test: Unitarios, de Integración y Funcionales
```yaml
services:
  - mongodb
script:
# Test
- mvn -Dtest=**/*Test test
# Integration Test
- if [ $TRAVIS_TEST_RESULT == 0 ];
     then  mvn -Dtest=**/*IT package; 
     else  echo "ERRORES!!! ... se abortan resto de test"; 
  fi
# Functional Testing
- if [ $TRAVIS_TEST_RESULT == 0 ];
     then  mvn -Dtest=**/*FunctionalTesting verify;
     else  echo "ERRORES!!! ... se abortan resto de test"; 
  fi
```
### Sonarcloud
En el la cuenta de **Sonarcloud**, en la página `My Account>Security`, se ha generado un **token**.   
En la cuenta de **Travis-CI**, dentro del proyecto, en `More options>Settings`, se ha creado una variable de entorno llamada `SONAR` cuyo contenido es el **token** de **Sonar**.    
Se ha incorporado al fichero de `.travis.yml` para la conexión con Travis-CI lo siguiente:
```yml
# Sonarcloud
- mvn org.jacoco:jacoco-maven-plugin:prepare-agent verify
- mvn sonar:sonar -Dsonar.organization=miw-upm-github -Dsonar.host.url=https://sonarcloud.io -Dsonar.login=$SONAR


## Organización de test
>      * `>.\bin\phpunit --group users –repeat 20`
>      * `>.\bin\phpunit --group users`
>      * `>.\bin\phpunit --group users –testdox`

> :+1: Test independientes, y al finalizar, no han alterado la bd
* Test unitarios: `**/*Test`
   * Pruebas de métodos aislados con cierta complejidad
* Test de integración: `**/*IT`
   * Pruebas de la BD, Querys...
   * Pruebas completas de la lógica de negocio, correctas e incorrectas
* Test de funcionalidad: `**/*FunctionalTesting`
   * Pruebas de seguridad del API
   * Pruebas de las peticiones correctas del API
* Agrupación de test para pruebas locales (:exclamation: por orden alfabético):
   * `All<package>Tests`
   * `All<package>IntegrationTests`
   * `All<package>FunctionalTests`
* El test raíz dispara todos los test de la aplicación, es(:exclamation: ordenado por Test, IT, FunctionalTesting y orden alfabético):
   * `AllMiwTests`  

## Arquitectura de paquetes
![](https://github.com/miw-upm/betca-tpv-spring/blob/develop/docs/tpv-architecture.png)

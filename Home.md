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
>      * `>php bin/console/ doctrine:cache:clear
>      * `>doctrine:cache:clear-collection-region
>      * `>doctrine:cache:clear-entity-region
>      * `>doctrine:cache:clear-metadata
>      * `>doctrine:cache:clear-query
>      * `>doctrine:cache:clear-query-region
>      * `>doctrine:cache:clear-result
>      * `>doctrine:cache:contains
>      * `>doctrine:cache:delete
>      * `>doctrine:cache:flush
>      * `>doctrine:cache:stats
>      * `>doctrine:database:create
>      * `>doctrine:database:drop
>      * `>doctrine:database:import
>      * `>doctrine:ensure-production-settings
>      * `>doctrine:generate:crud
>      * `>doctrine:generate:entities
>      * `>doctrine:generate:entity
>      * `>doctrine:generate:form
>      * `>doctrine:mapping:convert
>      * `>doctrine:mapping:import
>      * `>doctrine:mapping:info
>      * `>doctrine:query:dql
>      * `>doctrine:query:sql
>      * `>php bin/console/ doctrine:schema:create
>      * `>doctrine:schema:drop
>      * `>doctrine:schema:update
>      * `>doctrine:schema:validate
>      * `>generate:doctrine:crud
>      * `>generate:doctrine:entity
>      * `>generate:doctrine:form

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
``

## Organización de test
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

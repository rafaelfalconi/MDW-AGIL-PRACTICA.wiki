

----

# Proyecto MDW-AGIL-PRACTICA. Tecnología PHP

#### Back-end y Fron-end con Tecnologías de Código Abierto (PHP). [Máster en Ingeniería Web por la U.P.M.](http://miw.etsisi.upm.es)
Este proyecto es la práctica de MDW AGIL desarrollada de forma colaborativa con el grupo.


## Routing
The RestBundle provides custom route loaders to help in defining REST friendly routes as well as reducing the manual work of configuring routes and the given requirements (like making sure that only GET may be used in certain routes etc.).

#### Install pakages for Fostrest
> 1. [Install FosrestBundle](http://symfony.com/doc/current/bundles/FOSRestBundle/1-setting_up_the_bundle.html)
>     * `>$ composer require friendsofsymfony/rest-bundle`
> 1. [Install JMSSerializerBundle](https://jmsyst.com/bundles/JMSSerializerBundle)
>     * `>$ composer require jms/serializer-bundle`
> 1. [Install JMSSerializerBundle](https://jmsyst.com/bundles/JMSSerializerBundle)
>     * `>$  composer req cors`
>     * `>$  composer require nelmio/cors-bundle`


## Config.yml
* ```# Nelmio CORS Configuration
nelmio_cors:
    defaults:
        allow_credentials: false
        allow_origin: ['*']
        allow_headers: ['*']
        allow_methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS']
        max_age: 3600
        hosts: []
        origin_regex: false ```

* ```# FOSRest Configuration
fos_rest:
    body_listener: true
    versioning: true
    param_fetcher_listener: true
    format_listener:
        rules:
            - { path: '^/api/', priorities: ['json'], fallback_format: json, prefer_extension: false }
            - { path: '^/', stop: true }
    view:
        view_response_listener: 'force'
        formats:
            json: true ```


## AppKernel.php
> ```public function registerBundles()
    {
        $bundles = array(
            // ...
            new FOS\RestBundle\FOSRestBundle(),
            new JMS\SerializerBundle\JMSSerializerBundle(),
            new Nelmio\CorsBundle\NelmioCorsBundle(),
            // ...
        );
        // ...
    } 
```



#Angular2 Simple Router Navigation App wiki

## Code name : angular2-base-components


## Scope

The scope of the system is to demonstate multiple routing and guards, to prevent un-protected navigation, the definition of dynamic form, the fusion of different framework such as jQuery, jQuery-UI, Semantic-UI and so on. Styles are written in SCSS code, the adaptiveness allows the correct visualization descending below 320px of screen size, with a mobile friendly interface.


## Architecture

The applicationhas been written in Angular2 2.4.0 framework and it has been designed to be distributed on ng (angular client) or node or any lite http server (lite-server, http-server, etc...). In this model we have not provided the Aot configuration for the Docker distribution, this distribution has been evaluated as custom image (you can find the Docker compose here : <work in progress>). The data layer has been server on Json Server, with a concurrent execution with the ng serving. These processes can be detached. 


## Distribution process

In the package we have different features you can execute by the `npm run-script` command 👍:
* `build` : the build process for the development environment, loading the dev configuration for the Json server access, the meta data, and so on ...
* `build-prod` :the build process for the production environment, loading the dev configuration for the Json server access, the meta data, and so on ... 
* the Json Server execution commands for the environments :

>  1. development: `json-server-dev`
>  2. production: `json-server-prod`
>  3. e2e test: `json-server-test`

* `start` to start concurrenty the development json server and the jit built application
* `prod` to start concurrenty the production json server and the jit built application
* other test and utility commands


## Data provisioning

The sample data is almost whole read-only, except for the Contacts, they have a specific CRUD operation set. The data provisioning was not in scope for the sample application.


## Issues

We are open to evaluate any posted issue on the project folder to improve the example. You can access to the issue section here : 
[Issue Tracker](https://github.com/hellgate75/angular2-base-components/issues)


## About the Author

My name's Fabrizio Torelli, and I play the role of Platform Lead in a great company in Dublin. I am passionate of clouding solutions and compact application distribution, this application is related to a personal study case on this technology.



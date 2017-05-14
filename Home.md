[Original Readme](https://github.com/nick-freitas/ReallyAwesomeFeatureRequests/wiki/Original-ReadMe)





Tech stack:
* OS: Ubuntu 16.04.2 LTS (Prod); Windows 10 (Dev)
* Server Side Scripting: TypeScript 2.3; Node 7.10
* Server Framework: Express.js 4.15 (REST)
* Caching: Varnish
* ORM: Sequelize
* MVVM (Frontend Framework): Angular 4.x
* CSS: Bootstrap 4-alpha (yay flex!)
* CI: Trevor CI
* Test: Mocha
* Automated Deployment: Chef
* SQL Generator: MySQL Workbench


_NOTE: This project contains the API, the admin interface, and the client interface. Normally I would break this up into 3 separate projects, but since this project is forked breaking it apart seems like a bad idea._


#### Possible addition
* Add reactions to posts in discussion threads
* Send email to client from request view
    * will require recording an email for the client
* Add stages to requests
    * e.g. Open -> Assigned (w/ associated user) -> Submitted to client for approval -> Complete
* Client interface to allow clients to be part of process
    * Client can post in discussion threads

    
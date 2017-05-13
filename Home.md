[Original Readme](https://github.com/nick-freitas/ReallyAwesomeFeatureRequests/wiki/Original-ReadMe)


Build a web application that allows the user to create "feature requests".

* Feature is added onto existing peace of software
* user is employee at IWS
    * if users can enroll with SSO solutions, whats stopping a non IWS user from registering?
* user signs in with OAuth
    * MFA?
    * Hook many SSO logins to one user
* there is a client that is requesting this feature
* users can create discussion threads
    * in a discussion thread, users can post, and subscribe to notifications (sms and/or email)
- properties:
    * title: short string
    * description: long string
    * client: a reference to a client
    * clientPriority: an int (1...n) where n is the number of requests a client has pending. priorities are unique to that request. if priority is already set, then the new request takes the priority and requests are shifted down according (think priority queue)
    * targetDate: timestamp
    * ticketURL: string; href to a ticket
    * productArea: a reference to a product area
    ---- Additional ----
    * createdBy: reference to user
    * status: the status of a feature (requested, completed)
    
    
Interface
* Application interface
    * Create feaute requests
    * See feature requeast
    * See feature requests
        * Filter by
            * client
            * creation user
        * Sort by
            * client AND/OR
            * priority
            * drag and drop component ???
* Admin interface
    * crud clients
    * crud product areas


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

    
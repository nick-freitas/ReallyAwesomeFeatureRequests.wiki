## Really Awesome Feature Requests

A web application that allows the user to create a request for a feature. A feature is functionality to be added onto an existing piece of software.

* User is employee at IWS
* User signs in with an OAuth SSO solution such as Auth0
    * Question: If users can enroll with SSO solutions, whats stopping a non IWS user from registering?
    * Question: Do we want to allow a single user to hook many SSO accounts to a single user
    * Consideration: Add 2FA
* There will be a client that is requesting this feature
* Users can create discussion threads
* In a discussion thread, users can post, and subscribe to notifications
    * SMS and Email


#### Feature properties
Features contain the following properties:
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

  
#### Interfaces
We need 2 interfaces for RAFR: The application inteface for regular user use, and the admin interface to update clients and product areas

* Application interface
    * Create feature requests
    * See list of feature requests
        * Filter by:
            * client
            * creation user
        * Sort by:
            * client AND/OR
            * priority
            * drag and drop component (Drag and drop component for sorting? what does that mean?)
    * See feature request
* Admin interface
    * CRUD clients
    * CRUD product areas
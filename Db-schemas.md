## subscriptionType
* id      pk
* type    string
### seed
* {1, "EMAIL"}
* {2, "SMS"}


## subscriptions
* id      int     pk
* thread  fk
* user    fk
* type    fk


## post
* id      int     pk
* user    fk
* content string
* thread  fk


## thread
* id      int     pk
* name    string


## user
* id          int     pk
* ssoId       string
* phoneNumber string
* email       string


## role
* id          int     pk
* role        string
### seed
* {1, "Admin"}
* {2, "Regular user"}


## client
* id      int     pk
* name    string
#### seed
* {1, "Client A"}
* {2, "Client B"}
* {3, "Client C"}


## productArea
* id      int     pk
* name    string
#### seed
* {1, "Product"}
* {2, "Billing"}
* {3, "Claims"}
* {4, "Reports"}


## feature
* id      int     pk
* title   string (short)
* description string (long)
* client  fk
* clientPriority  int (min 1)
* targetDate  timestamp
* ticketUrl   string
* productArea fk
* createdBy   fk
* status      fk



## status
* id      int     pk
* status  string
### seed
* {1, "Open"}
* {2, "Closed"}

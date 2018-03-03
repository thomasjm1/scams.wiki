# Backend Database

The backend database must provide the necessary persistence functionality for maintaining the application.

## Client Identities

The client identities must provide some details on clients connecting to the server.

### Table

* ID [integer, auto]
* Identifier [string]
* Profile [JSON]
* recovery [JSON]
* status [enum]

### Lifecycle

The rows must persist as long as the client is in use. Users can delete their accounts whenever desirable.

## Messaging

The messaging realm must provide the necessary functionality for sending and receiving messages. Messages have short lifetimes. 

### Table
* ID [integer, auto]
* Sender ID [integer, foreign key]
* Recipient ID [integer, foreign key]
* Content [String]
* Creation Timestamp [timestamp]
* Server received timestamp [timestamp]
* status [enum]
* Recipient received timestamp [timestamp]

## Telemetry

Telemetry stores events from the clients for purposes of improving the application.

### Table

* ID [integer, auto]
* Type [string]
* content [JSON]
* creation timestamp [timestamp]
* received timestamp [timestamp]

## Logging

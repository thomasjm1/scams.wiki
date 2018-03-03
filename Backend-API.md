# Backend API

The backend API runs on Google App Engine. It is developed in Python 3 using these libraries:

* Flask for HTTP functionality
* Peewee for relational database functionality

## API

The API provides several functions necessary for the application. Each API call expects to send and receive JSON objects.

### Register Client

Route: POST /clients

This API allows clients to register themselves with the server.

### Send Message

Route: POST /messages

This function allows a client application to send a message to another client application.

The function expects the following:

* Sender Identity [String]
* Recipient Identity [String]
* Message Content [String]
* Creation Timestamp [Timestsamp]

These backend is then responsible for forwarding these messages to the recipient. This API can accept an array of messages.

### Poll Messages

Route: GET /messages

This function retrieves a set of messages for a specific client application. The following parameters are allowed:

* type[string]: sender or recipient
* include content[boolean]: flag for whether returned messages should have content
* state[enum]: pending, unreceived
* time range[pair<timestamp, timestamp>]: range of when dates for messages to be received

Each message returned will contain the following information:

* identifier [string]
* sender [string]
* recipient [string]
* content [string]
* creation timestamp [timestamp]
* server received timestamp [timestamp]

### Acknowledge Message

Route: POST /messages/acknowledge

This function allows a client to mark a message as received, invalid, etc. It expects the following:

* Message identifier [string]
* status [enum]
* details [JSON]

### Post Telemetry

Route: POST /telemetry

This function allows clients to send telemetry data to the server. This function can accept an array of inputs.

Each input must contain the following:

* sender [String]
* content [JSON]
* creation timestamp [timestamp]

 

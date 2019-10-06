# Decision regarding internal backend service to service communication

Context:
We need to choose protocol and technology for communication between services
* need to allow sending messages to multiple receivers
* need to be easy to implement and use
* does not need to be suitable for human to service communication
* good for async, but real time not reuired

Decision:
* status: implemented
* decision: **MQTT protocol**
* made at: 2019.01

Consequences:
* mqtt is a communication protocol designed for internal Service - Service communication
* sender is not burdened with separately routing request to each service
* async data flow is easier to handle, no need to wait for all services to complete
* Event driven - "client wants data", services handle this event
* multiple services (**subscribers**) for gold price, stock price, db backup source) handle one client (**publisher**)
* no requirement for real-time data stream - reliable over responsive. Eg.: SignalR not used. 

--------------------------------------------------------
Alternatives to MQTT?
* stay with rest for every service in backend - easier implementation and maintenance - goto choice in real business world
* Azure service bus
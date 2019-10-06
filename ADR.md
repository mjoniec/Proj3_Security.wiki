# Decision regarding internal backend service to service communication

* communication protocol designed for internal Service - Service communication
* sender is not burdened with separately routing request to each service
* async data flow is easier to handle, no need to wait for all services to complete
* lighter (custom) service host type than core API for REST enforces
* Event driven - "client wants data", services handle this event
* multiple services (**subscribers**) for gold price, stock price, db backup source) handle one client (**publisher**)
* no requirement for real-time data stream - reliable over responsive. Eg.: SignalR not used. 

--------------------------------------------------------
Alternatives to MQTT?
* Azure service bus
* stay with rest for every service - easier implementation and maintenance
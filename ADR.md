## Decision regarding internal backend service to service communication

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

Alternatives to MQTT?
* stay with rest for every service in backend - easier implementation and maintenance - goto choice in real business world
* Azure service bus

--------------------------------------------------------
## What SOA provides?
1. Ability to upgrade or replace modules independently, without the need to change the rest of the solution.
1. Ability to have partial functionality of the solution already working and deployable to production (gold prices in usd) while additional functionality is development (currency exchange rates)
1. Clearer separation of dependancies, no need to install npm for backend services or import http api libraties for mqtt server project.

--------------------------------------------------------
Why MQTT?
* look at ADR page https://github.com/mjoniec/GoldBackend/wiki/ADR

--------------------------------------------------------
Why .net core project as a MQTT server and not some 3rd party lib?
* lighter (custom) service host type than core API for REST enforces
* complete control over data flow through backend services
* dependent upon my own service and not any 3rd party
--------------------------------------------------------

Why this MQTT nuget for server? 
* hive not free
* rabbit requires plugin and installation on host (erlang), has issues with QoS2 (duplicate messages)
* having server implementation in solution (rather than 3rd party) gives more control on what functionality should be implemented, and on possible bugtracking through logging 

--------------------------------------------------------
Why separate solutions for backend and frontend?
* node dependency on host 
* heavy number of packages for Angular

--------------------------------------------------------
Why .NET Core instead of .NET?
* should be a defauld choice if no specific reason exists to use ASP Framework
* nuget and modularity better suited for SOA
* better Cloud integration
* better configuration for multiple environments

--------------------------------------------------------
What would I change if I had a year:
* change frontend for some solid SPA
* currency exchange data
* use auto generating interface implementation for repositories - never done it in .net, once in Java Spring
* (unrelated to solution) change icon for vs project custom host- vs extension https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.2




What SOA provides?
1. Ability to upgrade or replace modules independently, without the need to change the rest of the solution.
1. Ability to have partial functionality of the solution already working and deployable to production (gold prices in usd) while additional functionality is development (currency exchange rates)
1. Clearer separation of dependancies, no need to install npm for backend services or import http api libraties for mqtt server project.

--------------------------------------------------------
Why MQTT?
* communication protocol designed for internal Service - Service communication
* sender is not burdened with separately routing request to each service
* async data flow is easier to handle, no need to wait for all services to complete
* lighter (custom) service host type than core API for REST enforces
* Event driven - "client wants data", services handle this event
* multiple services (**subscribers**) for gold price, stock price, db backup source) handle one client (**publisher**)
* no requirement for real-time data stream - reliable over responsive. Eg.: SignalR not used. 



--------------------------------------------------------
Why this MQTT? (.net core project with nuget dependencies)?
* hive not free
* rabbit requires plugin and installation on host (erlang), has issues with QoS2 (duplicate messages)
* having server implementation in solution (rather than 3rd party) gives more control on what functionality should be implemented, and on possible bugtracking through logging 

--------------------------------------------------------
Alternatives to MQTT?
* Azure service bus
* stay with rest for every service - easier implementation and maintenance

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




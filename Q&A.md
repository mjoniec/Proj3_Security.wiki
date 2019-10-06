What SOA provides?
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




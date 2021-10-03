This project **business value** is presenting the history of gold prices stacked with stock exchange rates for currencies. 
The purpose of this project was to **learn and practice**:
* SOA
* ASP .NET Core
* Azure: configuration, deployment, hosting
* JS and Angular
* MQTT

Despite this being an academic project I tried to "simulate" **real client business needs** whenever possible. Examples:
* It would make sence to introduce MQTT or some other way of internal server to server communication for a variety of reasons, some of which client would accept (performance, independend async responses, client not required to route request to each data source, separately for gold and stock). 
* However designing SOA architecture to abstract away only 2 external API calls is not something that reasonaby should be proposed. Addidional development time paired with more complex design and harder maintenance is **not something a real client would agree to** in terms of cost to value. 


## ADR

### Decision regarding internal backend service to service communication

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
### What SOA provides?
* Ability to upgrade or replace modules independently, without the need to change the rest of the solution.
* Ability to have partial functionality of the solution already working and deployable to production (gold prices in usd) while additional functionality is development (currency exchange rates)
* Clearer separation of dependancies, no need to install npm for backend services or import http api libraties for mqtt server project.

--------------------------------------------------------
### Why .net core project as a MQTT server and not some 3rd party lib?
* lighter (custom) service host type than core API for REST enforces
* complete control over data flow through backend services
* dependent upon my own service and not any 3rd party

--------------------------------------------------------
### Why this MQTT nuget for server? 
* hive not free
* rabbit requires plugin and installation on host (erlang), has issues with QoS2 (duplicate messages)
* having server implementation in solution (rather than 3rd party) gives more control on what functionality should be implemented, and on possible bugtracking through logging 

--------------------------------------------------------
### Why separate solutions for backend and frontend?
* node dependency on host 
* heavy number of packages for Angular

--------------------------------------------------------
### Why .NET Core instead of .NET?
* should be a defauld choice if no specific reason exists to use ASP Framework
* nuget and modularity better suited for SOA
* better Cloud integration
* better configuration for multiple environments

--------------------------------------------------------
### What would I change if I had a year:
* change frontend for some solid SPA
* currency exchange data
* use auto generating interface implementation for repositories - never done it in .net, once in Java Spring
* (unrelated to solution) change icon for vs project custom host- vs extension https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.2


### C4 Model

# System Context 
![System Context](https://user-images.githubusercontent.com/29787986/56458542-70c26180-6388-11e9-9893-e57ac5e6472a.png)

# Container
![Container Diagram](https://user-images.githubusercontent.com/29787986/63654740-bcde4200-c77e-11e9-9845-710d2719c93d.png)

# Components
![Component](https://user-images.githubusercontent.com/29787986/63654737-b8198e00-c77e-11e9-99eb-344d4bdb7c45.png)




## Sources

### SOA general

Main article 
https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/multi-container-microservice-net-applications/microservice-application-design#application-specifications

Circle - clean architecure
https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html

Api maturity
https://martinfowler.com/articles/richardsonMaturityModel.html

-------------------- 
### Core General Host 
mqtt server for non REST API Services types 

https://www.wintellect.com/creating-a-daemon-with-net-core-part-1/  
https://www.wintellect.com/creating-a-daemon-with-net-core-part-2/
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.2

-------------------- 
### MQTT 
Client | https://github.com/chkr1011/MQTTnet/wiki/Client 

What mqtt | https://blog.autsoft.hu/choosing-an-mqtt-broker-for-your-iot-project/ 

--------------------
### Local Service as a Client for External API - HTTP Client Factory

https://www.talkingdotnet.com/3-ways-to-use-httpclientfactory-in-asp-net-core-2-1/

--------------------
### Long running async process - strategy for handling requests 

https://farazdagi.com/2014/rest-and-long-running-jobs/
https://docs.microsoft.com/pl-pl/aspnet/core/web-api/action-return-types?view=aspnetcore-2.2#iactionresult-type

--------------------
### Gold prices data source
https://www.quandl.com/api/v3/datasets/WGC/GOLD_DAILY_AUD.json 
(50 calls limit for external api provider?)

--------------------
### Diagrams - C4 Model
https://c4model.com/

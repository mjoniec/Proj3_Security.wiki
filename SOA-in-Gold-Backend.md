### SOA general

Main article 
https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/multi-container-microservice-net-applications/microservice-application-design#application-specifications

Circle - clean architecure
https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html

Api maturity
https://martinfowler.com/articles/richardsonMaturityModel.html

-------------------- 
### Core Generic Host 
- for non REST API Services types 
- mqtt server 
- ext api client 

https://www.wintellect.com/creating-a-daemon-with-net-core-part-1/  
https://www.wintellect.com/creating-a-daemon-with-net-core-part-2/
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.2

-------------------- 
### MQTT 

used for internal Service - Service communication 

Client | https://github.com/chkr1011/MQTTnet/wiki/Client

What mqtt lib selected and why
- hive not free
- rabbit requires plugin and installation on host 
- more info at https://blog.autsoft.hu/choosing-an-mqtt-broker-for-your-iot-project/  

2 topics separate for requests and responses

--------------------
### Local Service as a Client for External API - HTTP Client Factory

https://www.talkingdotnet.com/3-ways-to-use-httpclientfactory-in-asp-net-core-2-1/

--------------------
### Long running async process - strategy for handling requests 

https://farazdagi.com/2014/rest-and-long-running-jobs/
https://docs.microsoft.com/pl-pl/aspnet/core/web-api/action-return-types?view=aspnetcore-2.2#iactionresult-type

--------------------
### Gold prices data source - 50 calls limit for external api provider?
https://www.quandl.com/api/v3/datasets/WGC/GOLD_DAILY_AUD.json 

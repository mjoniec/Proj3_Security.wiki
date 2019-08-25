*Gold.Service* 
- rest service to provide gold prices data
- ASP.NET Core REST API
- Core Rest Api
- Double data request strategy, first accepted, then return if created
- IOC, DI
- Autofac
- Swagger

*Data.Services*
- Logic between controllers and any data access
- IOC, DI

*Data.Services.Test*
- unit tests for services
- xUnit

--------------------------------------------------------
*Data.Model.Common*
- Nuget - intended to use outside of solution
- poco Model
- serializers and deserializers

--------------------------------------------------------
*Mqtt.Service*
- server providing mqtt protocol connectivity
- Service - .NET Core General Host
- only nuget dependent (no 3rd party software installation on host)

*Mqtt.Client* 
- sends and receives messages using mqtt server
- publish and subscribe as a listener on two separate topics (channels)
- fully async

--------------------------------------------------------
*ExternalGoldDataApiClient.Service*
- client of external API service
- Service - .NET Core General Host
- sends http request to external service, receives JSON response
- External JSON parsing 

*Data.Model.External*
- reverse engineered Model for External JSON
- casting to common model
- serializer to External Model C# object
- LINQ
- lib - intended to use inside of solution
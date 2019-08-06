The purpose of this project was to **learn and practice**:
* SOA
* ASP .NET Core
* Azure: configuration, deployment, hosting
* JS and Angular
* MQTT

while providing **useful functionality** - history of gold prices stacked with stock exchange rates for currencies.

Despite this being an academic project I tried to "simulate" **real client business needs** whenever possible. Examples:
* It would make sence to introduce MQTT or some other way of internal server to server communication for performance reasons. 
* However designing SOA architecture to abstract away 2 external API calls was not something that reasonaby should be proposed. Time and cost for development plus making the design more complex and harder to maintain is **not something a real client would agree to**. 

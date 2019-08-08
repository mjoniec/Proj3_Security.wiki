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

MarJonDemo - project presenting coding abilities of the author
* Total man hours spent: **16**

This project does not serve any business purpose yet. Eg.: It is not an invoice PDF importer into DB model with automatic bank account verification. It is on initial stage of putting 8 "hello word" applications, each for different aspect of solution, together to create a foundation for a solution.

## What is included:
https://github.com/mjoniec/MarJonDemo/blob/master/README.md

## How to run and test:
* Test on localhost as in instructions
* Test on Azure - ask author - automatic deployment is not yet done, only manual deployment was performed, server is mostly down due to maintenance cost.

### Postman:
Before test turn SSL certificate verification OFF

### HEADERS
KEY Content-Type VALUE application/json

### BODY FOR POST
{
	"requests":
	[
		{
			"ix": 11, "name": "aaa", "visits": null, "date": "2018-01-01"
		},
		{
			"ix": 12, "name": "bbb", "visits": 7, "date": "2018-01-02"
		}
	]
}

### GET
http://localhost:54871/api/Request?ZUMO-API-VERSION=2.0.0

![Get localhost expected result](https://github.com/mjoniec/MarJonDemo/blob/master/localhostGetResult.png)

### POST LOCALHOST
http://localhost:54871/api/Request?ZUMO-API-VERSION=2.0.0

### POST AZURE
https://marcinjoniecxmltest.azurewebsites.net/api/Request?ZUMO-API-VERSION=2.0.0



![POST Azure result printscreen](https://github.com/mjoniec/MarJonDemo/blob/master/azureDbAfterSuccessfulPost.png)
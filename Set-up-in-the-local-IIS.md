### Let's prepare an environment
Enable IIS Manager (if it is not enabled):
* Open _Windows Features_ window
* Expand _Internet Information Service_
* Expand _Web Management Tools_
* Select _IIS Management Console_
* Push _Ok _and Wait until everything is installed 

![Enable IIS Manager](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/21763185-1ddb-4eb4-b2bf-93e3dc3c7a6e/2018-11-06_0145.png)


### Important !  
Install [Current .NET Core Hosting Bundle installer (direct download)](https://www.microsoft.com/net/download/thank-you/dotnet-runtime-2.1.5-windows-hosting-bundle-installer) and restart Windows. 

### Prepare ASP.Net Core Environment   
Every time after publishing to local IIS (into some folder), configuration should be changed for proper work according to local IIS sites settings, paths, domains etc.  
To avoid manual configuration editing (when some important values can be changed and pushed to the repo) let's prepare our own local configuration. 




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

1. Set an environment variable globally:  
Open the **Control Panel > System > Advanced system settings** and add or edit the **ASPNETCORE_ENVIRONMENT** value: **Staging**
![ASPNETCORE_ENVIRONMENT value](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/58681df1-7259-4b3a-b9f6-d64caae93292/2018-11-06_0225.png)   
More about [Using multiple environments in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments?view=aspnetcore-2.1)

2. Add additional _appsetting.Staging.json_ to both SPA and API projects:
* Right click on the project **> Add new > App Setting File**
* Enter name: _appsettings.Staging.json_ an push _Add_
* Add this file to _.gitignore_
* Copy everything from _appsettings.Development.json_ to _appsettings.Staging.json_
![Staging config](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/7e4ac38c-1d89-49a8-a77b-31921641ef78/2018-11-06_0239.png)
  
### Deploy to the local IIS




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
* Open the **Control Panel > System > Advanced system settings** and add or edit the **ASPNETCORE_ENVIRONMENT** value: **Staging**
![ASPNETCORE_ENVIRONMENT value](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/58681df1-7259-4b3a-b9f6-d64caae93292/2018-11-06_0225.png)   
More about [Using multiple environments in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments?view=aspnetcore-2.1). Useful for CI/CD with ASP.Net core.
* Reboot Windows

2. Add additional _appsetting.Staging.json_ to both SPA and API projects:
* Right click on the project **> Add new > App Setting File**
* Enter name: _appsettings.Staging.json_ an push _Add_
* Add this file to _.gitignore_
* Copy everything from _appsettings.Development.json_ to _appsettings.Staging.json_
![Staging config](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/7e4ac38c-1d89-49a8-a77b-31921641ef78/2018-11-06_0239.png)
  
### Deploy to the local IIS  
* Right click on any ASP project in the solution and select _Publish_
* Select _Folder_ and choose a folder for publishing, for example: C:\Web\spa
![Choose folder](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/7d970803-9ff2-4770-a770-c1f139c72fc4/2018-11-06_0256.png)
* Push _Publish_
* Go to **IIS Manager** 
* _Add Website_  and fill fields, for example: 
![Add Website](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/106bed4b-06dc-4574-8a26-b7c0d2f9b52d/2018-11-06_0305.png)
* Push _Ok_
* Now you can browse running instance in the browser by url, for example: http://localhost:8080/
* Repeat steps for next ASP project 

So far, for now both projects published and have an urls, for exmaple:
* SPA: http://localhost:8080/
* API: http://localhost:8090/

Open _appsetting.Staging.json_ in **SPA** project and edit it:   
`"AuralizaitionEndpoint": "http://localhost:8090/api/Auralizarion"`
![SPA: Staging config](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/35028a16-a6ea-4b24-be8f-c83574881258/2018-11-06_0321.png)
Save it and Publish **SPA** again.

Open _appsetting.Staging.json_ in **API** project and edit it:  
`"AllowedOrigins": [  
    "http://localhost:8080",  
    "http://127.0.0.1:8080"  
  ]`  
![API: staging config](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/e7b0db3a-e813-4e3a-8029-c24a896c370f/2018-11-06_0326.png)  
Save it and Publish **API** again.

Done.

PS: both projects can be merged into one, the resulted project will be easier to config and deploy. 




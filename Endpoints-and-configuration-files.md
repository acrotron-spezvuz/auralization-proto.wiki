## API  
### Endpoints
1. _/swagger_ or _/index.html_ - endpoints for Swagger UI
2. _/api/auralization_ - auralization endpoint, wrapper of NAFlib
### Configuration files  
1. _nlog.config_ - configuration for NLog logging package
2. _appsettings.json_ - configuration for production environment
3. _appsettings.Development.json_ - configuration for development environment 
4. _appsettings.<Environment>.json - configuration for <Environment> environmont

> {  
>  "Logging": {      
>    "LogLevel": {  
>      "Default": "Trace",  
>      "Microsoft": "Information"  
>    }  
>  },  
>  "AllowedOrigins": [  
>    "http://an-url-of-the-spa-project"  
>  ]}

**AllowedOrigins** is for _CORS_, it is a list of domains as shown above. Only allowed domains can make a cross-domain requests to the api. Basically this list contain only one item: an **URL** of the **SPA** project without trailing slash '/'.

### Important
All _appsettings_ must contain the same json structure, otherwise a **production** config will be used.  

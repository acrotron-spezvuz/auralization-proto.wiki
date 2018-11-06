## API  
### Endpoints
1. _/swagger_ or _/index.html_ - endpoints for Swagger UI
2. _/api/auralization_ - auralization endpoint, wrapper of NAFlib

### Configuration files  
1. _nlog.config_ - configuration for NLog logging package
2. _appsettings.json_ - configuration for production environment
3. _appsettings.Development.json_ - configuration for development environment 
4. _appsettings.< Environment >.json_ - configuration for < Environment > environmont

> {  
>  "Logging": {      
>    "LogLevel": {  
>      "Default": "Trace",  
>      "Microsoft": "Information"  
>    }  
>  },  
>  "AllowedOrigins": [  
>    "an-url-of-the-spa-project"  
>  ]}

**AllowedOrigins** is for _CORS_, it is a list of domains as shown above. Only allowed domains can make a cross-domain requests to the api. Basically this list contain only one item: an **URL** of the **SPA** project without trailing slash '/'. Example: 
1. Production configuration: 
`"AllowedOrigins": [
    "http://auralization.us-east-1.elasticbeanstalk.com"]`
2. Development configuration:
`"AllowedOrigins": [
    "https://localhost:44395"]`
3. Standalone IIS configuration depends on selected domain names.

## SPA
### Endpoints
1. _/_ or _/index.html_ - main web page, auralization source and results
2. _/api/config_ - configuration endpoint, returns an url of the auralization api

### Configuration files  
1. _appsettings.json_ - configuration for production environment
2. _appsettings.Development.json_ - configuration for development environment 
3. _appsettings.< Environment >.json_ - configuration for < Environment > environmont
 
>{  
>  "ApiSettings": {  
>    "AuralizaitionEndpoint": "an-url-of-the-api-project"  
>  }}  

**AuralizaitionEndpoint** is a url to the **API** project. Example: 
1. production configuration:  
`"AuralizaitionEndpoint": "http://auralization-api.us-east-1.elasticbeanstalk.com/api/Auralizarion"`
2. Development configuration: `"AuralizaitionEndpoint": "https://localhost:44321/api/Auralizarion"`
3. Standalone IIS configuration depends on selected domain names.
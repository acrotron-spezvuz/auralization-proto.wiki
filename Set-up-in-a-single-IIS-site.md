### Important
Updates for more flexible deploy are committed to the repository

### Prepare  
Staging environment will be used for all next steps to avoid production configuration changes. How to configure environment: [[Set-up-local-IIS-environment]]
* API project will have _api_ alias and http://localhost/api url with auralization endpoint http://localhost/api/api/auralization.
* SPA project will have _spa_ alias and http://localhost/spa url.

### Prepare API project  
#### Block all requests from other domains
1. Open _appsettings.Staging.json_ 
2. Remove all values from `AllowedOrigins`, leave empty brackets: `"AllowedOrigins": []`
#### Allow requests from other domains
1. Open _appsettings.Staging.json_ 
2. Add domains to the `AllowedOrigins` list, example: `"AllowedOrigins": [ "http://example.com", "http://www.example.com" ]`

### Preapare SPA Project
1. Open _appsettings.Staging.json_ 
2. Change value of `AuralizaitionEndpoint` to `/api/api/auralization`, example: `"AuralizaitionEndpoint": "/api/api/Auralizarion"`

## Deploy to Default Web Site 

1. Publish API and SPA projects into folders using wizard or command prompt 
2. Open IIS Manager and select _Default Web Site_
3. Open context menu (right click) and select _Add Application_
4. Fill form and press _Ok_.   

**API site example:**

![Api Auralization](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/b7dcca1e-1970-452b-ac0b-bd08329c7f40/api_app_example.png)

**SPA site example:**

![Spa Site ](https://content.screencast.com/users/DoctorBishop/folders/Jing/media/5c9690a3-fb6c-4d2b-bc93-12d9fd81012f/spa_app_example.png)

Done! 

## General
UI Component is an Asp.Net Core 2.1 application Auralization.SPA. The project contains two main parts:
1. Index.html ( HTML UI with Bootsrap, Javascript and AJAX calls )
2. Configuration API

### Index.html
_Index.html_ is a static file.  
When page is fully loaded, JavaScript function gets a configuration from `/api/config`. This configuration contains Auralization API endpoint, basically stored in _appsettings.json_ (_appsettings.Development.json_ for developing process).

### Configuration API
Single endpoint for HTTP GET method is in _Controllers/ConfigController.cs_. It returns Auralization Api endpoint form configuration file. 

### Config




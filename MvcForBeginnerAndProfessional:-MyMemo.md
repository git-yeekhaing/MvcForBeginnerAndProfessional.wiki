### ASP.NET MVC – Basic
### ASP.NET MVC – Routing
* In case of ASP.NET Webform application, the request handler is a file (i.e. aspx file) and in case of ASP.NET MVC Framework, the request handler is the Controller Actions.  
* All the configured routes of an ASP.NET MVC application stored in the RouteTable and this Route table will be used by the Routing engine to determine the appropriate handler class or file for an incoming request.
* At runtime, Routing engine uses the Route table for matching the incoming request’s URL pattern against the URL patterns defined in the Route table. We can register one or more URL patterns to the Route table at Application_Start event.
* You can register a route in the RouteConfig class, which is in RouteConfig.cs file under the App_Start folder
* After configuring the routes in RouteConfig class, you need to register it in the Application_Start() event in the Global.asax file.
![Routing Process](https://dotnettutorials.net/wp-content/uploads/2018/07/Routing-in-ASP.NET-MVC-Application-768x567.png)
##### Custom Routing in ASP.NET MVC

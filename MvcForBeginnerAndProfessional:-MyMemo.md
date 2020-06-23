### ASP.NET MVC – Basic
### ASP.NET MVC – Routing
* In case of ASP.NET Webform application, the request handler is a file (i.e. aspx file) and in case of ASP.NET MVC Framework, the request handler is the Controller Actions.  
* All the configured routes of an ASP.NET MVC application stored in the RouteTable and this Route table will be used by the Routing engine to determine the appropriate handler class or file for an incoming request.
* At runtime, Routing engine uses the Route table for matching the incoming request’s URL pattern against the URL patterns defined in the Route table. We can register one or more URL patterns to the Route table at Application_Start event.
* You can register a route in the RouteConfig class, which is in RouteConfig.cs file under the App_Start folder
* After configuring the routes in RouteConfig class, you need to register it in the Application_Start() event in the Global.asax file.
![Routing Process](https://dotnettutorials.net/wp-content/uploads/2018/07/Routing-in-ASP.NET-MVC-Application-768x567.png)
#### Custom Routing in ASP.NET MVC
* if you want to follow your own convention then you would need to modify the default route or you need to create your own route. 
* You can configure your custom route using the MapRoute extension method. You need to provide at least two parameters in MapRoute function i.e. route name and URL pattern. The Default parameter is optional.
* The Route Constraint in ASP.NET MVC Routing allows us to apply a **regular expression** to a URL segment to restrict whether the route will match the request. In simple words, we say that **Route constraint is a way to put some validation around the defined route**.
* id = UrlParameter.Optional //Defaut value for above defined parameter  
   constraints :new { id = @"\d+" } //Restriction for id
* new { controller = "^H.*", action = "^Details$|^About$" } //Restriction for controller and action

##### What is the difference between Routing and URL Rewriting?
URL rewriting is focused on mapping one URL (new URL) to another URL (old URL) while routing is focused on mapping a URL to a resource.
URL rewriting rewrites your old URL to a new one while routing never rewrites your old URL to a new one but it maps to the original route.

##### How is the routing table created in ASP.NET MVC?
When an MVC application first starts, the Application_Start() method in global.asax is called. This method calls the RegisterRoutes() method. The RegisterRoutes() method creates the routing table for the MVC application

#### Attribute Routing in ASP.NET MVC




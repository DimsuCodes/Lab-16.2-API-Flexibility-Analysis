# Lab-16.2-API-Flexibility-Analysis

1. Over and under fetching

With REST, over fetching if an endpoint returns more information than required. So if I just want the name of a particular user, calling GET /api/users/: id would return their email address, id, and a whole host of other information. I could also under-fetch, where the information returned by an endpoint isn't sufficient, requiring further calls. For example, to get all tasks under all projects, I would have to call GET /api/projects, then for each project, call GET /api/projects/:id/tasks. This could result in a large number of calls. GraphQL eliminates both issues; I can specify all the relevant top-level and sub-objects in one query.

2. Number and type of Endpoints

As mentioned above, there will typically be many endpoints under a REST API, such as /api/users/login, /api/projects, /api/projects/:projectId/tasks, etc. There is generally just one endpoint on a GraphQL server, with the contents of the response determined by the query. All available types and sub-objects can be defined in the schema, so it acts as a kind of "menu" of what you can request. This is very beneficial to front-end development, allowing auto-completion of valid fields and types, and errors will be thrown if an invalid field or type is requested. I find myself constantly referring to the list of routes, or opening Postman, to see what I can expect from any given endpoint of my REST APIs.

3. Caching

 Its One endpoint for each object, the response can easily be cached by a client. As most of the data is fetched via the same endpoint, this is not as straightforward to achieve with GraphQL. However, it can be very useful if there is more than one client of an API, for example a web and native mobile app, each requiring slightly different data. Each can then query for just the required fields, saving bandwidth on the server. Given the relatively small amount and simple nature of the data I'm working with, I think REST would be preferable for TaskMaster. It's much simpler to implement, and test, and allows for easy caching.

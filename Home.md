# RoadsterBlog

This library is not intended to be used for big commercial products without modification! It is simply here to give developers a basic structure to work with, without having to write boilerplate code.

**Quick Jump**
-   [Configuration](Config.mdex.php)
-   [Routing](Routing.md)
-   [Error Handling](#)
-   [Creating Views](ViewCreation.md)
-   [Repository and Models](RepositoryAndModels.md)
-   [Getting An Article](GetArticle.mdhp)

---

### Services

The _RoadsterBlog_ library loads a set of services to handle the communication between your database and views. By default, the 
services are loaded in the `index.php` and provided globally using the `$ServiceProvider` variable

Using these, you can access database-manipulation logic, as well as loading data straight from the database into a usable class instance.

[Home](Home.mdndex.php) / Routing

## Patterns

Roadster makes use of parameter patterns to define dynamic routes. For example, using the following pattern `/blog/{id}/view` will match:

| Routes              |
| ------              |
| /blog/1/view        |
| /blog/31/view       |
| /blog/my-post/view  |

Once a route matches a pattern, the parameter of that pattern is automatically loaded into `variables[]` in the ViewManager, accessible 
using the `$ServiceProvider` variable:

```php
$ServiceProvider->ViewManager->variables['id'];
```


## Creating route

Using this pattern matching method, we can define a route that handles multiple requests, removing the need to create
multiple routes.

You can define your routes in the '_routes.php_' file, in the root directory. 
For example; to accept `https://<mysite.com>/about_me`, do:

```php
Route::set('/about_me',function($ServiceProvider){
    // renders the about.php file in the views folder
    $ServiceProvider->ViewManager->RenderView("about", null);
});
```

You can use patterns to define a sub-route, using parameters. For example, to access a blog by id (https://<site>.com/blog/13)

```php
Route::set('/blog/{id}',function($ServiceProvider){
    // get the id from the route
    $id = $ServiceProvider->ViewManager->variables['id'];

    // loading the id into a view model
    $vm = new ViewModel();
    $vm->name = "Blog View";
    $vm->data = [
        "id" => $id
    ];

    // renders the view, passing the id in a model
    $ServiceProvider->ViewManager->RenderView("view_blog", $vm);
});
```
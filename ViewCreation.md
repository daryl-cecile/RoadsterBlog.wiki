[Home](Home.mdndex.php) / View Creation



## Views

Views reside in the `/support/views` folder, as a `.php` file. These files must start with:

```php
<?php
/**
 * @var ViewModel $Model
 * @var NSServiceProvider $ServiceProvider
 */
```

This will ensure `$ServiceProvider` and `$Model` is loaded an ready to use when the view is called to be displayed

Any view models and data passed during the `RenderView()` call in the router will be loaded into the `$Model` variable and will
be available throughout the lifetime of the view.

## Partials

In addition to views, which returns a whole webpage, partials can be used to embed sections of php into views. These partials are 
stored in the `/support/partials` folder as a `.php` file, and must start with:

```php
<?php
/**
 * @var ViewModel $Model
 * @var NSServiceProvider $ServiceProvider
 */
```


## Rendering

To render a view, simply call the following, passing the view file name (without the extension) and a view model (or null, if not needed):

```php
$ServiceProvider->ViewManager->RenderView($viewName,$model);
```

To render a partial, simply call the following, passing the partial file name (without the extension) and a view model (or null, if not needed):

```php
$ServiceProvider->ViewManager->RenderPartial($partialName,$model);
```
ApiDocs is a simple Laravel 5 package that will automatically generate API documentation from your routes.php file.

### Config file
In file config/apidocs.php change password:
```php
return [
    'title' => 'Api Documentation',
    'password' => '123',
    'routes' => 'Http/Routes/api.php'
];
```
### Add content to docs
In api routes add comments
```php
/**
* @title Homepage
* @description Get all categories
* @group Homepage
* @param
* @return id, name, image
*/
Route::get('homepage', 'Api\HomeController@getCategories')->name('api.home');
```
### API documentation viewer
Open apidocs/login in your URL

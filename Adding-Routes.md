## Here's a basic usage example:
```php
use \PlugRoute\PlugRoute;

$route = new PlugRoute();

$route->get('/', function() {
    echo 'basic route';
});

$route->on();
``` 

## Additing routes
> Route Type **GET**
```php
$route->get('/', function() {
    echo 'Hello!!';
});
```

> Route Type **POST**
```php
$route->post('/', function() {
    echo 'Hello!!';
});
```

> Route Type **ANY** accept requet **GET/POST**
```php
$route->any('/home', function() {
    echo 'Use when requests are types GET and POST';
});
```

## Defining dynamic routes
```php
$route->get('/{something}', function() {
    echo 'dynamic route';
});

$route->get('/{something}/test/{something}', function() {
    echo 'other dynamic route';
});
```

## Getting values
```php
$route->get('/{something}', function($data) {
    var_dump($data); // array (size=1) 0 => string 'something' (length=5)*
});

// /news/games/sport
$route->get('/news/{value1}/{value2}', function($data) {
    var_dump($data); //array (size=2) 0 => string 'games' (length=1) 1 => string 'sport' (length=1)*
});
```
###### * Return with xdebug installed.

## Route group
```php
$route->group('/news', function($route) {
    $route->get('/', function() {
        echo 'news basic route';
    });

    $route->get('/{something}', function() {
        echo 'news dynamic route';
    });

    $route->get('/{something}/test/{something}', function() {
        echo 'news other dynamic route';
    });
});
``` 
## Working Classes
```php
$route->get('/', '\Path\To\Class@method');
```
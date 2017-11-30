## ResourceTrait
The resource trait is an extension to the Laravel Controller resource, allowing for fully customizable CRUD, in only a couple lines.

- [Requirements](#requirements)
- [Implementation](#implementation)
- [Advanced Usage](#advanced-usage)
  - [Events](#events)
  - [Repositories](#repositories)
  - [Main Logic](#main-logic)
  - [Error Messages](#error-messages)

## Requirements

 - The **HasResourceInterface** trait requires the [LaravelJsonResponse](https://github.com/kevupton/laravel-json-response) package.

**It is a requirement that the middleware of this package is implemented!**
*(Please view the package for details on how to implement.)*
 
 - This trait also requires the model to be an **[Ethereal](ethereal)** model. Otherwise validation will not work on `store` and `update`. (Alternatively you could just implement the [HasValidation](hasvalidation) trait on your model).


## Implementation
An example implementation would be as follows:

### Define a parent Controller(optional)
```php
<?php

namespace App\Http\Controllers;

use Kevupton\Ethereal\Traits\HasResourceInterface;

class ResourceController extends Controller
{
    use HasResourceInterface;
}
```

### Define the Child Controller

```php

namespace App\Http\Controllers;

use App\TestA;

class TestController extends ResourceController
{
    public static $class = TestA::class;
}
```

### Define the Route
```php
\App\Http\Controllers\TestController::routes();
```
Create a simple resource controller which defines resource functionality. By default the **ResourceTrait** requires a `getClass()` method which returns the class to use for the CRUD.

### Define your Controller
Then just extend the `ResourceController.php` on each use:
```php
<?php

namespace App\Http\Controllers\v1;

use App\Http\Controllers\ResourceController;
use My\Example\Namespace\Models\Product;

class ProductController extends ResourceController
{
    protected $class = Product::class;
}
```

## Advanced Usage

All methods correspond with the [Laravel Restfull Resource](https://laravel.com/docs/5.1/controllers#restful-resource-controllers).

### Events

There are two main events that fire on each resource method. These are:
- **before{Method}**
- **after{Method}**

To implement, all you have to do is create a function in the controller with the appropriate name and it will fire.
Example: 
```php
<?php

namespace App\Http\Controllers\v1;

use App\Http\Controllers\ResourceController;
use My\Example\Namespace\Models\Product;
use Illuminate\Http\Request;

class ProductController extends ResourceController
{
    protected $class = Product::class;

    protected function beforeShow(Request $request, $id) { //can have more arguments if you need. ($request, $id1, $id2, $id3)
        //runs here
    }

    protected function afterShow(Request $request, $id) { 
        //runs here
    }
}
```
## Repositories

### Main Logic
Modifying the main logic which runs each method.
Create a method called **{method}Main** and place the logic in there.

```php
    protected function showMain(Request $request, $id) {
       $this->json()->addErrors($this->getErrorMessage('not-found'));
    }
```

### Error Messages
Creating custom error messages.
```php

```

## missing Lumen resource route

There is an utility function you can use to build all the resource routes:

```php
/**
* Creates a bunch of resource routes which link to the specified controller.
*
* @param $app Laravel\Lumen\Application application instance to run the methods on.
* @param $prefix string the prefix of the application URL.
* @param $group string the id of the base route
* @param $controller string the controller class location to use.
* @param array $list the list of resources to use
* @param array $except the list of resources not to use
* @param bool $require_id
*/
function lumen_resource($app, $prefix, $group, $controller, array $list = [], array $except = [], $require_id = true):
```

for example, by adding this function to your routes files:

```php
// routes\web.php
lumen_resource($router, 'v1/user', 'v1.users', 'App\Http\Controllers\User\UsersController');
```

will produce the following routes:

| Verb   | Path                                        | NamedRoute                   | Controller                                                         | Action         | Middleware       |
|--------|---------------------------------------------|------------------------------|--------------------------------------------------------------------|----------------|------------------|
| GET    | /v1/user                                    | v1.users.index               | App\Http\Controllers\User\UsersController                          | index          | cors             |
| GET    | /v1/user/create                             | v1.users.create              | App\Http\Controllers\User\UsersController                          | create         | cors             |
| POST   | /v1/user                                    | v1.users.store               | App\Http\Controllers\User\UsersController                          | store          | cors             |
| GET    | /v1/user/{id}                               | v1.users.show                | App\Http\Controllers\User\UsersController                          | show           | cors             |
| GET    | /v1/user/{id}/edit                          | v1.users.edit                | App\Http\Controllers\User\UsersController                          | edit           | cors             |
| PUT    | /v1/user/{id}                               | v1.users.update              | App\Http\Controllers\User\UsersController                          | update         | cors             |
| DELETE | /v1/user/{id}                               | v1.users.destroy             | App\Http\Controllers\User\UsersController                          | destroy        | cors             |
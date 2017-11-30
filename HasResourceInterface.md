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

### Define a parent Controller (recommended)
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

// or

\App\Http\Controllers\TestController::routes(['index', 'store']); // for only those methods
```

To change the default path (which is the `snake_case` of the controller short name (excluding 'Controller')) use:
```php
$path = 'my/custom/path';
$namespace = 'Auth';
$actionOverrides = [];
\App\Http\Controllers\TestController::routes(['index', 'store'], $path, $actionOverrides, $namespace);
```

## Advanced Usage

Override the controller methods by creating or own based on one of the route keys: `['index', 'store', 'show', 'update', 'destroy']`

```php
<?php

namespace App\Http\Controllers;

use App\TestA;
use Illuminate\Http\Request;

class TestController extends ResourceController
{
    public static $class = TestA::class;
    
    protected function index (Request $request)
    {
        return ['my custom index'];
    }
}
```


exmaple route table:

| Verb   | Path                                        | NamedRoute                   | Controller                                                         | Action         | Middleware       |
|--------|---------------------------------------------|------------------------------|--------------------------------------------------------------------|----------------|------------------|
| GET    | /v1/user                                    | v1.users.index               | App\Http\Controllers\User\UsersController                          | index          | cors             |
| POST   | /v1/user                                    | v1.users.store               | App\Http\Controllers\User\UsersController                          | store          | cors             |
| GET    | /v1/user/{id}                               | v1.users.show                | App\Http\Controllers\User\UsersController                          | show           | cors             |
| PUT    | /v1/user/{id}                               | v1.users.update              | App\Http\Controllers\User\UsersController                          | update         | cors             |
| DELETE | /v1/user/{id}                               | v1.users.destroy             | App\Http\Controllers\User\UsersController                          | destroy        | cors             |
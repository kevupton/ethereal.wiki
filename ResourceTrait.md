#**ResourceTrait**#
The resource trait is an extension to the Laravel Controller resource, allowing for fully customizable CRUD, in only a couple lines.

- [Requirements](#requirements)
- [Implementation](#implementation)
- [Usage](#usage)

##*Requirements*##
The **ResourceTrait** requires the [JsonTrait](#json)
Example: (Added to the base controller which is extended by the resource controller)
```php
<?php

namespace App\Http\Controllers;

use Kevupton\Ethereal\Traits\Controller\JsonTrait;
use Laravel\Lumen\Routing\Controller;

class BaseController extends Controller
{
    use JsonTrait;
}
```
##*Implementation*##
An example implementation would be as follows:
#####Define the Route#####
```php
    Route::resource('product', 'ProductController']);
```
#####Define a parent Controller######(optional)
```php
<?php

namespace App\Http\Controllers;

use Kevupton\Ethereal\Traits\Controller\ResourceTrait;

class ResourceController extends BaseController
{
    protected $class;

    use ResourceTrait;

    /**
     * Gets the current objects class
     *
     * @return string the Ethereal class name
     */
    function getClass()
    {
        return $this->class;
    }
}
```
Create a simple resource controller which defines resource functionality. By default the **ResourceTrait** requires a `getClass()` method which returns the class to use for the CRUD.

#####Define your Controller#####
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

##*Usage*##
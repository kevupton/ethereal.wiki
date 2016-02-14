#**Resource Trait**#
The resource trait is an extension to the Laravel Controller resource, allowing for fully customizable CRUD, in only a couple lines.

##*Implementation**##
A simple example implementation would be as follows:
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
Create a simple resource controller which defines resource functionality.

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
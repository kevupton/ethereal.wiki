#**Repository**##
The repository is a simple wrapper class to surround an eloquent model. 
It will provide additional functionality in terms of handling a specific eloquent class and is also a nice place to put any custom database logic. 

- *[Gettting Started](getting-started)*

##Getting Started##
It is fairly simple to get started, all you need to do is setup extend the `Kevupton\Ethereal\Repositories\Repository`.

```php
<?php namespace Kevupton\Processor\Repositories;

use Kevupton\Ethereal\Repositories\Repository;
use Kevupton\Processor\Exceptions\ProcessLogException;
use Kevupton\Processor\Models\ProcessLog;


class ProcessLogRepository extends Repository {

    protected $exceptions = [
        'main' => ProcessLogException::class, //custom exception extending Ethereal\Exception
    ];

    /**
     * Retrieves the class instance of the specified repository.
     *
     * @return string the string instance of the defining class
     */
    function getClass()
    {
        return ProcessLog::class; \\Returning the ethereal model class
    }
}
```

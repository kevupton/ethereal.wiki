#**Ethereal**#

 - [Usage](#usage)
  - [Extending the Class](#extending-the-class)
  - [Relationships](#relationships)

This is core class of the package. Extends Laravel Model package directly, providing some simple extra functionality to increase development.

##**Usage**##
####Extending the Class####
Simply extend the Ethereal class instead of the Laravel Model class when creating your models.
```php
<?php namespace My\Namespace\Location;

use Kevupton\Ethereal\Models\Ethereal;

class Example extends Ethereal { }
```

####Relationships####
The Ethereal model handles relationships a little bit differently. Instead of creating a function for each relationship like in the Laravel Model, Ethereal allows you to simply define them in a custom array. 
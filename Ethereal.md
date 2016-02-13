#**Ethereal**#

 - [Usage](#usage)
  - [Extending the Class](#extending-the-class)

This is core class of the package. Extends Laravel Model package directly, providing some simple extra functionality to increase development.

##**Usage**##
####Extending the Class####
Simply extend the Ethereal class instead of the Laravel Model class when creating your models.

    <?php namespace My\Namespace\Location;
    
    use Kevupton\Ethereal\Models\Ethereal;
    
    class Example extends Ethereal { }
#**MorphModel**##
This model is one of the cooler classes within the Ethereal package. 

- [How it Works](#how-it-works)
  - [The Database](#the-database)
  - [The Models](#the-models)
- [Usage](#usage)
  - [Saving and Creating](#saving-and-creating)
  - [Variables](#variables)

##**How it Works**##
The morphing ability within Laravel is quite cool. So what I have decided to do is extend that functionality even further to the Ethereal class. 
The best way to describe how it works it to give you an example scenario.

#####The Database#####
Take this database structure example
```
products
    id - integer
    name - string
    category - string
    price - double
    morph_id - integer
    morph_type - string

cars
    id - integer
    dealer - string
    model - string

bike
    id - integer
    wheel_type - string
    nb_gears - date
```

In this example, the product can morph into both a car and a bike. So it could represent something of a shop selling bikes and cars. What this structure does is it allows to take the columns which are common in both and move them into one table. Preventing duplication of structure, allowing for future modifications to be effortless.

#####The Models#####
So lets build the Ethereal models and relationships for them. 

To begin with we need to start with the `Product.php` class:
```php
<?php namespace My\Example\Namespace;

use Kevupton\Ethereal\Models\Ethereal;

class Product extends Ethereal {
    // table name
    protected $table = 'products';

    // validation rules
    public static $rules = array(
        'name' => 'required',
        'category' => 'required',
        'price' => 'required|numeric',
        'morph_id' => 'required|numeric',
        'morph_type' => 'required'
    );

    // relationships
    public static $relationsData = array(
        'morph' => array(self::MORPH_TO),
    );

    protected $fillable = array(
        'name', 'category', 'price', 'morph_id', 'morph_type'
    );
}
```

Take not of the `public static $relationsData`. This is what makes the morph model work. 

Now lets create `Car.php` class:

```php
<?php namespace My\Example\Namespace;

use Kevupton\Ethereal\Models\MorphModel;

class Car extends MorphModel { //Extends the MorphModel instead of Ethereal
    // table name
    protected $table = 'cars';

    //MorphModel required fields
    protected $morphBy = 'morph'; //the table column that it is morphed on example morph_id morph_type
    protected $morphTable = 'products'; //the name of the parent table
    protected $morphModel = Product::class; //the class of the parent table

    // validation rules
    public static $rules = array(
        'dealer' => 'required',
        'model' => 'required'
    );

    // mass assignment white-list
    protected $fillable = array( 
        'dealer', 'model'    
    );
}
```

The main fields in this example are: `$morphBy` `$morphTable` and `$morphModel`. These are the three properties that tell it where to link to.


##**Usage**##
Now that we have our models and database created, we can use the morph code to do anything a normal model could do, but have it apply to both parent and child.
#####Saving and Creating#####
Example:
```php

    $input = array(
        'name' => 'test',
        'price' => 10,
        'category' => 'second-hand',
        'dealer' => 'john\'s cars',
        'model' => 'Ford Falcon'
    );

    $car = Car::create($input);
    $car1 = new Car($input);
    /**
     * The MorphModel will merge the validation requirements of the parent
     * and child then check if it passes.
     */
    if ($car1->save() || $car->hasErrors()) {
        /**
         * Passed on parent and child validation.
         * Successfully created two database records. One in the Products table, then one in
         * the car table.
         */
    } else {
        /**
         * The morph model will return the errors from both the Product model and
         * Car model.
         */
        $errors = $car->errors();
    }

```
If the action was a success this will have modified two database records at the same time. 

#####Variables#####
Accessing the attributes is as simple as requesting the name like a normal Laravel Model. 
However in this case, the MorphModel can also access the parent scope attributes, returning those if requested too.
Example:
```php
    $car = Car::find($id);
    
    $car->name;
    //is equivalent as doing 
    $car->dealer;
    
    //the parent attributes are accessible by the child.
    
    $car->name = 'tester'; 
    $car->save(); // this will change the Product name field that is associated with that car.
```

If you want to access the parent directly, all you have to do is use the class name as snakecase.
Example:
```php
    $car->product instanceof Product::class == true

    //or if the name of the class had more than one word: 
    $car->product_test instanceof ProductTest::class == true
``` 
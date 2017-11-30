The main class which contains all of the custom traits.

- [Extending the Class](#extending-the-class)
- [Validation](#validation)
  - [Example](#example)
  - [Custom Validator](#custom-validator)
  - [Custom Rules](#custom-rules)
- [Relationships](#relationships)
  - [Example](#example-1)
  - [Arguments](#rel-arguments)
  - [Custom Has Many Through](#custom-has-many-through)
- [Events](#events)
  - [Example](#example-2)
- [In Action](#in-action)

This is core class of the package. Extends Laravel Model package directly, providing some simple extra functionality to increase development.

## Extending the Class
Simply extend the Ethereal class instead of the Laravel Model class when creating your models.
```php
    <?php namespace My\Namespace\Location;

    use Kevupton\Ethereal\Models\Ethereal;

    class Example extends Ethereal { }
```

## Validation
The Ethereal class will handle all of your validation before any insertion or updating of the database. 
It requires that you define a set of rules in your class 

### Example

The rules must be declared in a static array within the Ethereal class, containing ` $id => $rules `.
```php
    public static $rules = array(
        'payment_id' => 'required|integer',
        'payment_type' => 'required|max:128',
        'is_refund' => 'boolean',
        'is_complete' => 'boolean',
        'paid_amount' => 'numeric|min:0',
        'currency_code' => 'max:7|exists:currencies,code',
        'purchase_id' => 'required|foreign_int:purchases,id'
    );
```

Then there are a couple of ways to determine whether you have errors or not. 
The save method will return directly whether it was successful or not. If it returns false then there will be errors. 
To retrieve the errors simply use the `$model->errors()` method.

```php
    $model = new Example($data);
    if ($model->save()) {
        //is success
    } else {
        //returns msg bad of errors.
        $errors = $model->errors();
    }
```

or 
```php
    $model = Example::create($data);
    if ($model->hasErrors()) {
        //is success
    } else {
        $errors = $model->errors();
    }
```

### Custom Validator
Ethereal allows you to build your own custom validation class and use for the validation of the Ethereal. All that is required is that you declare a property called validator. For example.
```php
    protected $validator = CustomValidator::class;
```
By default Ethereal uses its own `Kevupton\Ethereal\Validation\CustomValidator` class.

### Custom Rules
Ethereal comes with a few custom validation rules. 

## Relationships
The Ethereal model handles relationships a little bit differently. Instead of creating a function for each relationship like in the Laravel Model, Ethereal allows you to simply define them in a custom array. 

### <a id="rel-example">Example</a>

```php
    public static $relationsData = array(
        'country' => array(self::BELONGS_TO, Country::class, 'country_a2'),
        'profile' => array(self::HAS_MANY, Profile::class),
        'balances' => array(self::HAS_MANY, Balance::class),
    );
```

### <a id="rel-arguments">Arguments</a>
A complete list of example relationships can be found below. It is basically the function name in the first field of the array, followed by the function arguments. 

```php
    array(
        'relationship-name' => array(self::MORPH_TO, $name, $type, $id),
        'relationship-name' => array(self::MORPH_MANY, $related, $name, $type, $id, $localKey),
        'relationship-name' => array(self::MORPH_ONE, $related, $name, $type, $id, $localKey),
        'relationship-name' => array(self::MORPH_TO_MANY, $related, $name, $table, $foreignKey, $otherKey, $inverse),
        'relationship-name' => array(self::MORPH_BY_MANY, $related, $name, $table, $foreignKey, $otherKey),
        'relationship-name' => array(self::BELONGS_TO, $related, $foreignKey, $otherKey, $relation),
        'relationship-name' => array(self::BELONGS_TO_MANY, $related, $table, $foreignKey, $otherKey, $relation),
        'relationship-name' => array(self::HAS_MANY, $related, $foreignKey, $localKey),
        'relationship-name' => array(self::HAS_ONE, $related, $foreignKey, $localKey),
        'relationship-name' => array(self::HAS_MANY_THROUGH, $related, $foreignKey, $localKey),
        'relationship-name' => array(self::HAS_MANY_THROUGH_CUSTOM, $related, $foreignKey, $localKey),
    )
```

### Custom Has Many Through
This function has been added to enable a relationships between two tables on a dual primary key basis. Take this table structure example.
```
game
    id - integer
    name - string

player
    id - integer
    name - string

player_games
    game_id - integer
    player_id - integer
    played_at - date
```

This relationship will allow a `player` to retrieve all the `games` played directly through a joiner table. 

## Events

Ethereal will call specific functions when certain events are fired.

- **beforeSave**
- **afterSave**
- **beforeCreate**
- **afterCreate**

### Example
```php
    public function beforeSave() {
        /** Code goes here... */
    }
```

## In Action

```php
<?php namespace My\Example\Namespace;

use Kevupton\Ethereal\Models\Ethereal;

class PaymentInfo extends Ethereal {
    // table name
	protected $table = 'payment_info';

    // validation rules
    public static $rules = array(
        'payment_id' => 'required|integer',
        'payment_type' => 'required|max:128',
        'is_refund' => 'boolean',
        'is_complete' => 'boolean',
        'paid_amount' => 'numeric|min:0',
        'currency_code' => 'max:7|exists:currencies,code',
        'purchase_id' => 'required|foreign_int:purchases,id'
    );

    // relationships
    public static $relationsData = array(
        'payment' => array(self::MORPH_TO),
        'currency' => array(self::BELONGS_TO, Currency::class, 'foreignKey' => 'currency_code', 'otherKey' => 'code'),
        'purchase' => array(self::BELONGS_TO, Purchase::class)
    );
    
    public function beforeSave() {
        if ($this->isDirty('currency_code')) {
            $this->currency_code = strtoupper($this->currency_code);
        }
    }

    protected $fillable = array(
        'payment_id', 'payment_type', 'is_refund', 'is_complete',
        'paid_amount', 'currency_code', 'purchase_id'
    );
}
```
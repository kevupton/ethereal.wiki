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
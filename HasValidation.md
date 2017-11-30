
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
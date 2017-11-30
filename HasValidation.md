
## Validation
The **HasValidation** trait will handle all of your validation before any **saving** event. 
It requires that you define a set of rules in your class.

### Example

The rules must be of the same syntax as the `Validator` in laravel.

```php
<?php

namespace App;

use Kevupton\Ethereal\Traits\HasValidation;

class Example
{
    use HasValidation;

    public $rules = [
        'payment_id' => 'required|integer',
        'payment_type' => 'required|max:128',
        'is_refund' => 'boolean',
        'is_complete' => 'boolean',
        'paid_amount' => 'numeric|min:0',
        'currency_code' => 'max:7|exists:currencies,code',
        'purchase_id' => 'required|integer|exists:purchases,id'
    ];

}
```

### Error Handling

If the validator fails then a `Illuminate\Validation\ValidationException` will be thrown.

If you use the [LaravelJsonResponse](https://github.com/kevupton/laravel-json-response) your validation errors will be automatically caught by the middleware and formatted back for you.

Otherwise just surround your code with a try catch

```php
try {
    $model->save();
}
catch (Illuminate\Validation\ValidationException $e) {
    // do something here
}
```
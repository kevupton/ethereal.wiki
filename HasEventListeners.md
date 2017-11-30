This trait can be quite powerful in that it allows you to subscribe to your model events from within your model.

### Pattern

It looks for accessible methods with a pattern following `anything_eventname_event_handler` where the Event Name is **followed** by **_event_handler**. Also **NOTE** it can be in an case. It doesnt have to be snake case. It separates the words.

### Example

```php

<?php

namespace App;

use Kevupton\Ethereal\Traits\HasEventListeners;

class Example
{
    use HasEventListeners;

    public static function savedEventHandler (Example $model)
    {
         // run when this model is saved
    }
}

```
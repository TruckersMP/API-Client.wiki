To get the current TruckersMP rules as shown [here](https://truckersmp.com/rules), you can call the `rules()` method on the `Client` instance:

### Example

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\Client();

$rules = $client->rules()->get();
```

This will return an instance of the `Rule` model.

## The Model

To get the data from the model, a couple of helpful getters have been created as shown below.

| Method  | Type | Description |
| ------------- | ------------- | ------------- |
| `getRules()`  | string | The rules in a markdown format  |
| `getRevision()`  | int | The version of the rules  |
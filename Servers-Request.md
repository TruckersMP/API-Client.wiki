If you want to get the server information, you can call the `servers()` method on the `Client` instance, as shown below:

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient\Client();

$servers = $client->servers()->get();
```

This will return an instance of `ServerCollection`.

## The Collection

The `ServerCollection` returns an array of `Server` models. You can loop through the servers like so:

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient\Client();
$servers = $client->servers()->get();

foreach ($servers as $server) {
    // $ban is an instance of a `Server` model
}
```

## The Model

To get the data from the model, a number of helpful getters have been created as shown below.

| Method  | Type | Description |
| ------------- | ------------- | ------------- |
| `getId()`  | int | ...  |
| `getId()`  | int | ...  |
| `getId()`  | int | ...  |
| `getId()`  | int | ...  |

### Example

Below is an example of how you would get the name for each server:

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient\Client();
$servers = $client->servers()->get();

foreach ($servers as $server) {
    $name = $server->getName();
}
```
## Installation

You can install the package via [Composer](https://getcomposer.org/). Run the following command:

```bash
composer require truckersmp/api-client
```

To use the package, use Composer's autoload:

```php
require_once('vendor/autoload.php');
```

## Usage

Once you have installed the package, you can create a new instance of the Client:

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\Client();

```

### Additional Config

This package uses [Guzzle](https://github.com/guzzle/guzzle) for gathering data from the API. If you want to change the Guzzle [configuration](http://docs.guzzlephp.org/en/stable/), you can pass an array to the Client during initialization:

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\Client([
    // Guzzle config
]);

```

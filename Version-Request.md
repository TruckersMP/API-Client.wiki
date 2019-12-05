You can get the current the current TruckersMP version information by calling the `version()` method on the `Client` instance:

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient\Client();

$version = $client->version()->get();
```

This will return an instance of the `Version` model.

## The Model

To get the data from the model, a couple of helpful getters have been created as shown below.

| Method  | Type | Description |
| ------------- | ------------- | ------------- |
| `getName()`  | string | The name of the current version  |
| `getNumeric()`  | string | The numeric name of the current version  |
| `getStage()`  | string | The current stage in the development process  |
| `getETS2MPChecksum()`  | Checksum | Checksum information for ETS2MP  |
| `getATSMPChecksum()`  | Checksum | Checksum information for ATSMP  |
| `getTime()`  | Carbon | The time that the version was released  |
| `getSupportedETS2GameVersion()`  | string | The ETS2 version that is supported  |
| `getSupportedATSGameVersion()`  | string | The ATS version that is supported  |

### Example

Below is an example of how you could use the version information:

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient\Client();
$version = $client->version()->get();

echo 'The current version of TruckersMP is {$version->getName()}
     which supports v{$version->getSupportedETS2GameVersion()} of ETS2
     and v{$version->getSupportedATSGameVersion()} of ATS.';
```

## The Checksum Model

Both the `getETS2MPChecksum()` and `getATSMPChecksum()` methods return an instance of a `Checksum` model. The model has 2 getters as shown below:

| Method  | Type | Description |
| ------------- | ------------- | ------------- |
| `getDLL()`  | string | The checksum of the DLL for the specified game  |
| `getADB()`  | string | The checksum of the ADB for the specified game  |
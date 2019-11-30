You can get the information for a player by calling the `player()` method on the `Client` instance. This method takes 1 parameter which can either be the players SteamID64 or TruckersMP ID like so:

**SteamID64**

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\Client();

$player = $client->player('76561198154335536')->get();
```

**TruckersMP ID**

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\Client();

$player = $client->player(28159)->get();
```

This will return an instance of the `Player` model.

## The Model

To get the data from the model, a number of helpful getters have been created as shown below.

| Method  | Type | Description |
| ------------- | ------------- | ------------- |
| `getId()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
| `getName()`  | int | Content Cell  |
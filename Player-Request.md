You can get the information for a player by calling the `player()` method on the `Client` instance. This method takes 1 parameter which can either be the players SteamID64 or TruckersMP ID like so:

**SteamID64**

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient\Client();

$player = $client->player('76561198154335536')->get();
```

**TruckersMP ID**

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient\Client();

$player = $client->player(28159)->get();
```

This will return an instance of the `Player` model.

## The Model

To get the data from the model, a number of helpful getters have been created as shown below.

| Method  | Type | Description |
| ------------- | ------------- | ------------- |
| `getId()`  | int | The TruckersMP ID of the player requested  |
| `getName()`  | string | The players username  |
| `getAvatar()`  | string | The URL to the players avatar used on the website  |
| `getSmallAvatar()`  | string | The URL to the players small avatar (32px x 32px)  |
| `getJoinDate()`  | Carbon | The date and time the user registerd (UTC)  |
| `getSteamID64()`  | string | The players SteamID64  |
| `getGroupId()`  | int | The ID of the group the player belongs to  |
| `getGroupName()`  | string | The name of the group the player belongs to  |
| `isBanned()`  | bool | If the user is currently banned  |
| `getBannedUntilDate()`  | ?Carbon | The date and time the ban will expire (UTC) or null if not banned or ban is permanent  |
| `hasBansHidden()`  | bool | If the players bans are hidden  |
| `isAdmin()`  | bool | If the player is an admin or not  |
| `getCompanyId()`  | int | The players company ID  |
| `getCompanyName()`  | string | The players company name  |
| `isInCompany()`  | bool | If the player is in a company  |
| `getCompanyMemberId()`  | int | The players company member ID  |

### Example

Below is an example of how you would get the players name:

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient\Client();
$player = $client->player(28159)->get();

$name = $client->getName();
```
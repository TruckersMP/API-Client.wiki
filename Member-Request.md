- [Introduction](#introduction)
- [Getting Members](#getting-members)
- [Available Methods](#available-methods)

## Introduction

Each company member relates to a player and you can the information for a member by executing the following request. If you want to get all the members for a company, check out the [[Members Request]] page,

## Getting Members

To get the information about a member, you can call the `member(int $id)` method on an instance of `CompanyRequest`. This will return an instance of `CompanyMember`.

```php
<?php

require_once('vendor/autoload.php');

$client = new TruckersMP\APIClient();
$member = $client->company(1)->member(1)->get(); // This is an instance of `CompanyMember`
```

## Available Methods

The `CompanyMember` model has a couple of methods to get additional information about the company members.

- [getId]()
- [getUserId]()
- [getUsername]()
- [getSteamId]()
- [getRoleId]()
- [getRole]()
- [getJoinDate]()

## Method Listing
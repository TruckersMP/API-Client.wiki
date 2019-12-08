- [Introduction](#introduction)
- [Getting Members](#getting-members)
- [Available Methods](#available-methods)

## Introduction

...

## Getting Members

...

## Available Methods

The `MemberIndexRequest` has a couple of methods to get additional information about the company members.

- [getMembers](#method-members)
- [getCount](#method-count)

## Method Listing

<a name="method-members"></a>
`getMembers()`

The `getMembers` method returns an instance of `MemberCollection` which is an array of `CompanyMember` models. Below is an example of how you might get the names of all the members in the company.

```php
$names = [];
$members = $client->company(1)->members()->get();

foreach ($members->getMembers() as $member) {
    array_put($names, $member->getName());
}

var_dump($names);
```

<a name="method-count"></a>
`getCount()`

The `getCount` methods returns the number members in the company.

```php
$members = $client->company(1)->members()->get();
$count = $members->getCount();

echo 'There are {$count} members in this company.';
```
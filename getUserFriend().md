### Description
Getting user friend list from page like [this](https://myanimelist.net/profile/rl404/friends).

### Parameter
Parameter | Type | Description
--- | --- | ---
user | string | Username

### Usage
```php
$myScraper = new MalScraper();

$myUserFriend = $myScraper::getUserFriend('rl404');
// or
$myUserFriend = $myScraper->getUserFriend('rl404');
```

### Return
Array data of with [friend data model](#friend-data-model).

#### User Data Model
Property | Type | Description
--- | --- | ---
image | string | User image URL
name | string | Username
last_online | string | Last time user online
friend_since | string | Date starting become friend
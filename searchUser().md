### Description
Getting list of result searching username from page like [this](https://myanimelist.net/users.php?q=rl404).

### Parameter
Parameter | Type | Description
--- | --- | ---
q | string | Query of your search (Min. 3 letters)
page | integer | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myResult = $myScraper::searchUser('rl404');
// or
$myResult = $myScraper->searchUser('rl404');
```

### Return
Array data of [search user data model](#search-user-data-model).

#### Search User Data Model
Property | Type | Description
--- | --- | ---
image | string | URL of the image
name | string | Name of the user
last_online | string | Date of their last online
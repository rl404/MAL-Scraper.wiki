### Description
Getting list of result searching people name from page like [this](https://myanimelist.net/people.php?q=hanazawa).

### Parameter
Parameter | Type | Description
--- | --- | ---
q | string | Query of your search (Min. 3 letters)
page | integer | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myResult = $myScraper::searchPeople('hanazawa');
// or
$myResult = $myScraper->searchPeople('hanazawa');
```

### Return
JSON of a [response](method-and-response#response) with array of [search people data model](#search-people-data-model) as data.

#### Search People Data Model
Property | Type | Description
--- | --- | ---
image | string | URL of the image
id | string | ID of the people in MyAnimeList
name | string | Name of the people
nickname | string | Nickname of the people
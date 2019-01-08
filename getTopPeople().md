### Description
Getting list of most favorited people from page like [this](https://myanimelist.net/people.php).

### Parameter
Parameter | Type | Description
--- | --- | ---
page | integer | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myTopPeople = $myScraper::getTopPeople();
// or
$myTopPeople = $myScraper->getTopPeople();
```

### Return
Array data of [top people data model](#top-people-data-model).

#### Top People Data Model
Property | Type | Description
--- | --- | ---
rank | string | Rank of the people
id | string | ID of the people in MyAnimeList
name | string | Name of the people
japanese_name | string | Japanese name of the people
image | string | URL to the image
birthday | string | Birthday date of the people
favorite | string | Number of user who favorite the people
### Description
Getting additional pictures of people from page like [this](https://myanimelist.net/people/1/Tomokazu_Seki/pictures).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | integer | ID of the people

### Usage
```php
$myScraper = new MalScraper();

$myPicture = $myScraper::getPeoplePicture(1);
// or
$myPicture = $myScraper->getPeoplePicture(1);
```

### Return
Array data of picture URL.
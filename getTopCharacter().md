### Description
Getting list of most favorited character from page like [this](https://myanimelist.net/character.php).

### Parameter
Parameter | Type | Description
--- | --- | ---
page | integer | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myTopCharacter = $myScraper::getTopCharacter();
// or
$myTopCharacter = $myScraper->getTopCharacter();
```

### Return
Array data of [top character data model](#top-character-data-model).

#### Top Character Data Model
Property | Type | Description
--- | --- | ---
rank | string | Rank of the character
id | string | ID of the character in MyAnimeList
name | string | Name of the character
japanese_name | string | Japanese name of the character
image | string | URL to the image
animeography | array | Array of [common data model](#common-data-model)
mangaography | array | Array of [common data model](#common-data-model)
favorite | string | Number of user who favorite the character

##### Common Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the anime or manga in MyAnimeList
title | string | Title of the anime or manga
### Description
Getting list of result searching character name from page like [this](https://myanimelist.net/character.php?q=shinobu).

### Parameter
Parameter | Type | Description
--- | --- | ---
q | string | Query of your search (Min. 3 letters)
page | integer | (Optional) Page number of the result (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myResult = $myScraper::searchCharacter('shinobu');
// or
$myResult = $myScraper->searchCharacter('shinobu');
```

### Return
JSON of a [response](method-and-response#response) with array of [search character data model](#search-character-data-model) as data.

#### Search Character Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the image
id | string | ID of the character in MyAnimeList
name | string | Name of the character
anime | array | An array of [common data model](#common-data-model)
manga | array | An array of [common data model](#common-data-model)

#### Common Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the anime or manga in MyAnimeList
title | string | Title of the anime or manga
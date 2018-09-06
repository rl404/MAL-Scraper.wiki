### Description
Getting character information from page like [this](https://myanimelist.net/character/1).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | integer | ID of the character

### Usage
```php
$myScraper = new MalScraper();

$myCharacterInfo = $myScraper::getCharacter(1);
// or
$myCharacterInfo = $myScraper->getCharacter(1);
```

### Return
JSON of a [response](method-and-response#response) with [character data model](#character-data-model) as data.

#### Character Data Model
Parameter | Type | Description
--- | --- | ---
id | string | ID of the character in MyAnimeList
image | string | URL to the character image
nickname | string | Nickname of the character
name | string | Name of the character
name_kanji | string | Kanji name of the character
favorite | string | How many users favorite the character
about | string | Description of the character
va | array | An array of [voice actor data model](#voice-actor-data-model)
animeography | array | An array of [common data model](#common-data-model)
mangaography | array | An array of [common data model](#common-data-model)

#### Voice Actor Data Model
Parameter | Type | Description
--- | --- | ---
id | string | ID of the people in MyAnimeList
name | string | Name of the people
role | string | Role of the people (English, Japanese, Italian, etc)
image | string | URL to the voice actor image

#### Common Data Model
Parameter | Type | Description
--- | --- | ---
image | string | URL to the image
id | string | ID of the anime or manga in MyAnimeList
title | string | Title of the anime or manga
role | string | Role of the character in the anime or manga (Main, Supporting, etc)
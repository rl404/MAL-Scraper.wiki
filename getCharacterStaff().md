### Description
Getting list of characters and people involved in the anime or manga from page like [this](https://myanimelist.net/anime/1/Cowboy_Bebop/characters).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | string | Either `anime` or `manga`
id | integer | ID of the anime or manga

### Usage
```php
$myScraper = new MalScraper();

$myInfo = $myScraper::getCharacterStaff('anime', 1);
// or
$myInfo = $myScraper->getCharacterStaff('anime', 1);
```

### Return
JSON of a [response](method-and-response#response) with [character and staff data model](#character-and-staff-data-model) as data.

#### Character and Staff Data Model
Property | Type | Description
--- | --- | ---
character | array | An array of [character data model](#character-data-model)
staff | array | An array of [staff data model](#staff-data-model)

#### Character Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the character image
id | string | ID of the character in MyAnimeList
name | string | Name of the character
role | string | Role of the character (Main, Supporting, etc)
va | array | An array of [voice actor data model](#voice-actor-data-model)

##### Voice Actor Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the people in MyAnimeList
name | string | Name of the voice actor
role | string | Role of the voice actor (Japanese, English, etc)
image | string | URL of the voice actor image

#### Staff Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the staff image
id | string | ID of the staff in MyAnimeList
name | string | Name of the staff
role | string | Role of the staff (Producer, Director, etc)
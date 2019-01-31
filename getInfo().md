### Description
Getting anime or manga information from page like [this](https://myanimelist.net/anime/1).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | string | Either `anime` or `manga`
id | integer | ID of the anime or manga

### Usage
```php
$myScraper = new MalScraper();

$myAnimeInfo = $myScraper::getInfo('anime', 1);
// or
$myAnimeInfo = $myScraper->getInfo('anime', 1);
```
### Return
Array data of [anime data model](#anime-data-model) or [manga data model](#manga-data-model) (depend on your parameter `type`).

#### Anime Data Model
Property | Type | Description
--- | --- | ---
id | string| ID of the anime in MyAnimeList
cover | string | URL to the anime cover
title | string | Anime title
title2 | array | An array of [alternative title data model](#alternative-title-data-model)
video | string | Link to watch the promotion video (usually from YouTube)
synopsis | string | Synopsis of the anime
score | string | Average score of the anime
voter | string | How many users giving their score
rank | string | Rank of the anime
popularity | string | Rank of popularity of the anime
members | string | How many users who are the member of the anime
favorite | string | How many users who favorite the anime
type | string | Type of the anime (TV, Movie, OVA, etc)
episodes | string | Number of anime episode
status | string | Status of the anime (Finished airing, Currently Airing, etc)
aired | array | An array of [date data model](#date-data-model)
premiered | string | The date of when the anime has been premiered
producers | array | An array of [common data model](#common-data-model)
licensors | array | An array of [common data model](#common-data-model)
studios | array | An array of [common data model](#common-data-model)
source | string | On what the anime is based on (e.g: based on a manga...)
genres | array | An array of [common data model](#common-data-model)
duration | string | Duration of each episode
rating | string | The rating of the anime (e.g: R18+..)
related | array | An array of [related data model](#related-data-model)
character | array | An array of [character data model](#character-data-model)
staff | array | An array of [staff data model](#staff-data-model)
song | array | An array of [song data model](#song-data-model)
review | array | An array of [anime review data model](#anime-review-data-model)
recommendation | array | An array of [recommendation data model](#recommendation-data-model)

#### Manga Data Model
Property | Type | Description
--- | --- | ---
id | string| ID of the manga in MyAnimeList
cover | string | URL to the manga cover
title | string | Manga title
title2 | array | An array of [alternative title data model](#alternative-title-data-model)
video | string | (always empty)
synopsis | string | Synopsis of the manga
score | string | Average score of the manga
voter | string | How many users giving their score
rank | string | Rank of the manga
popularity | string | Rank of popularity of the manga
members | string | How many users who are the member of the manga
favorite | string | How many users who favorite the manga
type | string | Type of the manga (Manga, Novel, etc)
volumes | string | Number of manga volume
chapters | string | Number of manga chapter
status | string | Status of the manga (Publishing, Finished, etc)
published | array | An array of [date data model](#date-data-model)
genres | array | An array of [common data model](#common-data-model)
authors | array | An array of [common data model](#common-data-model)
serialization | string | Magazine who serialize the manga
related | array | An array of [related data model](#related-data-model)
character | array | An array of [character data model](#character-data-model)
staff | array | An empty array
song | array | An empty array
review | array | An array of [manga review data model](#manga-review-data-model)
recommendation | array | An array of [recommendation data model](#recommendation-data-model)

#### Alternative Title Data Model
Property | Type | Description
--- | --- | ---
english | string | English name of the title
synonyms | string | Synonyms name of the title
japanese | string | Japanese name of the title

#### Date Data Model
Property | Type | Description
--- | --- | ---
start | string | Starting date (yyyy-mm-dd)
end | string | Ending date (yyyy-mm-dd)

#### Common Data Model
Property | Type | Description
--- | --- | ---
id | string | ID
name | string | Name

#### Related Data Model
> Key array can be anything depend on the related type (adaptation, side story, spin-off, etc)

Property | Type | Description
--- | --- | ---
[any] | array | An array of [small related data model](#small-related-data-model)

##### Small Related Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the anime or manga in MyAnimeList
title | string | Title of the anime or manga
type | string | Either anime or manga

#### Character Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the Character in MyAnimeList
name | string | Name of the character
role | string | Role of the character (Main, Supporting, etc)
image | string | Image of the character
va_id | string | ID of the voice actor/actress in MyAnimeList
va_name | string | Name of the voice actor/actress
va_role | string | Role of the VA (Japanese, English, etc)

#### Staff Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the staff in MyAnimeList
name | string | Name of the staff
role | string | Role of the staff (Producer, Director, etc)
image | string | Image of the staff

#### Song Data Model
Property | Type | Description
--- | --- | ---
opening | array | An array of the opening song name
closing | array | An array of the closing song name

#### Anime Review Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the review in MyAnimeList
username | string | Username
image | string | URL to the user image
helpful | string | Number of user who vote helpful
date | array | `date` and `time` as key array
episode | string | Number of anime episode watched by the user
score | array | `overall`, `story`, `animation`, `sound`, `character`, and `enjoyment` as key array
review | string | Review content 

#### Manga Review Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the review in MyAnimeList
username | string | Username
image | string | URL to the user image
helpful | string | Number of user who vote helpful
date | array | `date` and `time` as key array
chapter | string | Number of manga chapter read by the user
score | array | `overall`, `story`, `art`, `character`, and `enjoyment` as key array
review | string | Review content 

#### Recommendation Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the anime or manga in MyAnimeList
title | string | Name of the anime or manga
image | string | Url to the anime or manga image
user | string | Number of user who recommended the anime or manga
### Description
Getting information of user profile from page like [this](https://myanimelist.net/profile/rl404).

### Parameter
Parameter | Type | Description
--- | --- | ---
user | string | Username

### Usage
```php
$myScraper = new MalScraper();

$myUser = $myScraper::getUser('rl404');
// or
$myUser = $myScraper->getUser('rl404');
```

### Return
Array data of [user data model](#user-data-model).

#### User Data Model
Property | Type | Description
--- | --- | ---
username | string | Username
image | string | URL of the profile picture
last_online | string | User last online date
gender | string | User gender
birthday | string | Date of user birth
location | string | User location
joined_date | string | User joined date
forum_post | string | How many forum post the user posted
review | string | How many review the user wrote
recommendation | string | How many recommendation the user made
blog_post | string | How many blog post the user wrote
club | string | How many club the user joined
sns | array | An array of user links
friend | array | An array of [friend data model](#friend-data-model)
about | string | User 'about me' (in HTML format)
anime_stat | array | An array of [anime stat data model](#anime-stat-data-model)
manga_stat | array | An array of [manga stat data model](#manga-stat-data-model)
favorite | array | An array of [favorite data model](#favorite-data-model)

#### Friend Data Model
Property | Type | Description
--- | --- | ---
count | string | Number of friends
data | array | An array of `name` and `image` as key array

#### Anime Stat Data Model
Property | Type | Description
--- | --- | ---
days | string | How many total days of anime
mean_score | string | Average given score of all anime
status | array | An array of [anime status data model](#anime-status-data-model)
history | array | An array of [history data model](#history-data-model)

##### Anime Status Data Model
Property | Type | Description
--- | --- | ---
watching | string | Total watching anime
completed | string | Total completed anime
on_hold | string | Total on hold anime
dropped | string | Total dropped anime
plan_to_watch | string | Total plan to watch anime
total | string | Total all anime
rewatched | string | Total re-watched anime
episode | string | Total anime episode

#### Manga Stat Data Model
Property | Type | Description
--- | --- | ---
days | string | How many total days of manga
mean_score | string | Average given score of all manga
status | array | An array of [manga status data model](#manga-status-data-model)
history | array | An array of [history data model](#history-data-model)

##### Manga Status Data Model
Property | Type | Description
--- | --- | ---
reading | string | Total reading manga
completed | string | Total completed manga
on_hold | string | Total on hold manga
dropped | string | Total dropped manga
plan_to_read | string | Total plan to read manga
total | string | Total all manga
reread | string | Total re-read manga
chapter | string | Total manga chapter
volume | string | Total manga volume

#### History Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the anime or manga image
id | string | ID of anime or manga in MyAnimeList
title | string | Name of the anime or manga
date | string | When the user watch or read
status | string | Status of the anime or manga (watching, completed, on-hold, etc)
progress | string | Update progress of the anime or manga
score | string | Score given to the anime or manga

#### Favorite Data Model
Property | Type | Description
--- | --- | ---
anime | array | An array of [common data model](#common-data-model)
manga | array | An array of [common data model](#common-data-model)
character | array | An array of [character data model](#character-data-model)
people | array | An array of [people data model](#people-data-model)

#### Common Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the anime or manga image
id | string | ID of the anime or manga in MyAnimeList
title | string | Name of the anime or manga
type | string | Type of anime or manga (TV, Manga, Movie, etc)
year | string | Year the anime or manga started

#### Character Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the character image
id | string | ID of the character in MyAnimeList
name | string | Name of the character
media_id | string | ID of the anime/manga in MyAnimeList
media_title | string | Name of the anime/manga
media_type | string | Either anime or manga

#### People Data Model
Property | Type | Description
--- | --- | ---
image | string | URL to the people image
id | string | ID of the people in MyAnimeList
name | string | Name of the people
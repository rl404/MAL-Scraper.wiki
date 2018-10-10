### Description
Getting user friend list from page like [this](https://myanimelist.net/animelist/rl404).

### Parameter
Parameter | Type | Description
--- | --- | ---
user | string | Username
type | string | (Optional) Either `anime` or `manga` (`anime` for default)
status | string | (Optional) [Anime](#anime-status) or [manga](#manga-status) user status 

#### Anime Status
Id | Status
:---: | ---
1 | Watching
2 | Completed
3 | On-hold
4 | Dropped
5 | Planned
7 | All

#### Manga Status
Id | Status
:---: | ---
1 | Reading
2 | Completed
3 | On-hold
4 | Dropped
5 | Planned
7 | All

### Usage
```php
$myScraper = new MalScraper();

$myUserList = $myScraper::getUserList('rl404');
// or
$myUserList = $myScraper->getUserList('rl404');
```

### Return
Array data of [anime list data model](#anime-list-data-model) or [manga list data model](#manga-list-data-model) (depend on your parameter `type`).

#### Anime List Data Model
Property | Type | Description
--- | --- | ---
status | string | [Anime status](#anime-status)
score | string | Anime score given by the user
tags | string | Anime tags given by the user
is_rewatching | string | Is the user currently re-watching the anime.<br>_0_ is no.<br>_1_ is yes.
num_watched_episodes | string | How many episodes the user has watched
anime_title | string | Anime title
anime_num_episodes | string | How many episodes the anime has
anime_airing_status | string | _1_ is currently airing. <br>_2_ is finished airing. <br>_3_ is not airing yet.
anime_id | string | ID of the anime in MyAnimeList
anime_studios | array | List of [common data model](#common-data-model) array
anime_licensors | array | List of [common data model](#common-data-model) array
anime_season | array | Array of [season data model](#season-data-model)
has_episode_video | string | Does the anime has episode video.<br>_0_ is no.<br>_1_ is yes.
has_promotion_video | string | Does the anime has promotion video.<br>_0_ is no.<br>_1_ is yes.
has_video | string | Does the anime has video.<br>_0_ is no.<br>_1_ is yes.
video_url | string | URL to the anime video page
anime_url | string | URL to the anime main page
anime_image_path | string | URL to the anime picture
is_added_to_list | unknow | No idea :( (Always empty)
anime_media_type_string | string | Anime type (TV, OVA, Movie, etc)
anime_mpaa_rating_string | string | Anime rating (R+, PG-13, etc)
start_date_string | string | Date the user start watching
finish_date_string | string | Date the user finish watching
anime_start_date_string | string | Date the anime start airing
anime_end_date_string | string | Date the anime finish airing
days_string | string | How long the user spent
storage_string | string | Location the user store the anime (Hard Drive, External HD, DVD/CD, etc)
priority_string | string | Priority to watch the anime

#### Common Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the studio or licensor in MyAnimeList
name | string | Name of the studio or licensor

#### Season Data Model
Property | Type | Description
--- | --- | ---
year | string | Year
season | string | `Spring`, `Summer`, `Fall`, or `Winter`

#### Manga List Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the manga in MyAnimeList db (?)
status | string | [Manga status](#manga-status)
score | string | Manga score given by the user
tags | string | Manga tags given by the user
is_rereading | string | Is the user currently re-reading the manga.<br>_0_ is no.<br>_1_ is yes.
num_read_chapters | string | How many chapters the user has watched
num_read_volumes| string | How many volumes the user has watched
manga_title | string | Manga title
manga_num_chapters | string | How many chapters the manga has
manga_num_volumes | string | How many episodes the manga has
manga_publishing_status | string | _1_ is currently publishing. <br>_2_ is finished publishing. <br>_3_ is not airing yet.
manga_id | string | ID of the anime in MyAnimeList
manga_magazines | array | List of [common data model](#common-data-model) array
manga_url | string | URL to the anime main page
manga_image_path | string | URL to the anime picture
is_added_to_list | unknown | No idea :( (Always empty)
manga_media_type_string | string | Anime type (TV, OVA, Movie, etc)
start_date_string | string | Date the user start watching
finish_date_string | string | Date the user finish watching
manga_start_date_string | string | Date the anime start airing
manga_end_date_string | string | Date the anime finish airing
days_string | string | How long the user spent
storage_string | string | Location the user store the anime (Hard Drive, External HD, DVD/CD, etc)
retail_string | unknown | No idea :( (Always empty)
priority_string | string | Priority to watch the anime

#### Common Data Model
Property | Type | Description
--- | --- | ---
id | string | ID of the studio or licensor in MyAnimeList
name | string | Name of the studio or licensor

#### Season Data Model
Property | Type | Description
--- | --- | ---
year | string | Year
season | string | `Spring`, `Summer`, `Fall`, or `Winter`
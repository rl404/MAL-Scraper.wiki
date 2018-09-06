### Description
Getting list of top anime from page like [this](https://myanimelist.net/topanime.php).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | integer | (Optional) [Category of top anime](#top-anime-categories)
page | integer | (Optional) Page number of the result (1 as default)

#### Top Anime Categories
Category | Description
:---: | ---
0 | All anime
1 | Airing
2 | Upcoming
3 | TV
4 | Movie
5 | OVA
6 | Special
7 | By popularity
8 | By favorite

### Usage
```php
$myScraper = new MalScraper();

$myTopAnime = $myScraper::getTopAnime();
// or
$myTopAnime = $myScraper->getTopAnime();
```

### Return
JSON of a [response](method-and-response#response) with array of [top anime data model](#top-anime-data-model) as data.

#### Top Anime Data Model
Property | Type | Description
--- | --- | ---
rank | string | Rank of the anime in the category
image | string | URL to the image
id | string | ID of the anime in MyAnimeList
title | string | Title of the anime
type | string | Type of the anime (TV, Movie, OVA, etc)
episode | string | Number of anime episode
start_date | string | Date of starting date (ex. Apr 2009)
end_date | string | Date of finishing date (ex. Jul 2010)
member | string | How many users are the member of the anime
score | string | Average score of the anime
### Description
Getting list of top manga from page like [this](https://myanimelist.net/topmanga.php).

### Parameter
Parameter | Type | Description
--- | --- | ---
type | integer | (Optional) Category of top manga
page | integer | (Optional) Page number of the result (1 as default)

#### Top Anime Categories
Category | Description
:---: | ---
0 | All
1 | Manga
2 | Novels
3 | Oneshots
4 | Doujin
5 | Manhwa
6 | Manhua
7 | By popularity
8 | By favorite

### Usage
```php
$myScraper = new MalScraper();

$myTopManga = $myScraper::getTopManga();
// or
$myTopManga = $myScraper->getTopManga();
```

### Return
JSON of a [response](method-and-response#response) with array of [top manga data model](#top-manga-data-model) as data.

#### Top Manga Data Model
Property | Type | Description
--- | --- | ---
rank | string | Rank of the manga in the category
image | string | URL to the image
id | string | ID of the manga in MyAnimeList
title | string | Title of the manga
type | string | Type of the manga (Manga, Novel, Oneshot, etc)
volume | string | Number of manga volume
start_date | string | Date of starting date (ex. Apr 2009)
end_date | string | Date of finishing date (ex. Jul 2010)
member | string | How many users are the member of the manga
score | string | Average score of the manga
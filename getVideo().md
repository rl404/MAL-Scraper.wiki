### Description
Getting additional video from page like [this](https://myanimelist.net/anime/1/Cowboy_Bebop/video).

### Parameter
Parameter | Type | Description
--- | --- | ---
id | integer | ID of the anime
page | integer | (Optional) Page number of the video (1 as default)

### Usage
```php
$myScraper = new MalScraper();

$myVideo = $myScraper::getVideo(1);
// or
$myVideo = $myScraper->getVideo(1);
```

### Return
Array data of [video data model](#video-data-model).

#### Video Data Model
Property | Type | Description
--- | --- | ---
episode | array | Array of [episode data model](#episode-data-model)
promotion | array | Array of [promotion data model](#promotion-data-model)

##### Episode Data Model
Property | Type | Description
--- | --- | ---
episode | string | Episode number
title | string | Episode title
link | string | Link to watch the episode (in MyanimeList)

##### Promotion Data Model
Property | Type | Description
--- | --- | ---
title | string | Promotion video title
link | string | Link to watch the video (usually from YouTube)
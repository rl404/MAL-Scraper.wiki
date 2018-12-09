### Description
This method is really different than the rest. This method will print a `CSS` code for anime/manga cover from user list. For example: [this](https://raw.githubusercontent.com/rl404/MyAnimeList/master/Expander/coveranime.css)

### Parameter
Parameter | Type | Description
--- | --- | ---
user | string | Username of the list owner
type | string | Either `anime` or `manga`
style | string | (Optional) The `CSS` template for each cover ([this](https://raw.githubusercontent.com/rl404/MyAnimeList/master/Expander/coveranime.css) as default)

### Usage
This may be a little complex than the other method. These steps will help you to use the method:
1. Check the `CSS` style for the cover 
2. Get 1 sample of the code (because they are all the same)
3. Replace the ID with `{id}` and the image URL with `{url}` <br>
  For example:
    - `#more1{background-image:url(https://myanimelist.cdn-dena.com/images/anime/4/19644.jpg)}` <br>
       change to <br>
       `#more{id}{background-image:url({url})}`
    - `.data.image a[href*="/108989/"]{background-image: url(https://myanimelist.cdn-dena.com/images/manga/2/202712.jpg)}` 
      <br>
      change to <br>
      `.data.image a[href*="/{id}/"]{background-image: url({url})}`
    - `tr:hover .animetitle[href*='/37716/']:before{background-image:url(https://myanimelist.cdn-dena.com/images/anime/1889/93555.jpg)}` <br>
      change to <br>
      `tr:hover .animetitle[href*='/{id}/']:before{background-image:url({url})}`
    - etc.
4. Now you get the new shorten style
    > If there is a quote (`'` or `"`) in the new style, just be careful with the quote in method param or it will conflict.
5. Put the new shorten style in `style` param like below
```php
$myScraper = new MalScraper();

$myCover = $myScraper::getUserCover('rl404','anime','tr:hover .animetitle[href*="/{id}/"]:before{background-image:url({url})}');
// or
$myCover = $myScraper->getUserCover('rl404','anime','tr:hover .animetitle[href*="/{id}/"]:before{background-image:url({url})}');
```

### Return
String of `CSS` code.
## Installation
1. `composer require rl404/mal-scraper`
2. That's it.
#### Dependencies
- PHP 5.4+

## Usage
```php
require "vendor/autoload.php";
use MalScraper\MalScraper;

// Default (no caching, return array)
$myMalScraper = new MalScraper();

// Caching feature
$myMalScraper = new MalScraper([
    'enable_cache' => true,     // enable caching
    'cache_time' => 3600        // (optional) caching time in seconds (1 day as default)
]);

// Return http response json
$myMalScraper = new MalScraper([
    'to_api' => true,         	// convert return to http response
]);
```

## Method
List of methods can be seen on the wiki side bar.
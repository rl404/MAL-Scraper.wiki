## Installation
1. `composer require rl404/mal-scraper @dev`
2. That's it.
#### Dependencies
- PHP 5.3+
- [HTML DOM Parser](https://github.com/sunra/php-simple-html-dom-parser)

 > If you are using PHP 7.1+, please fix the DOM parser in `vendor\sunra\php-simple-html-dom-parser\Src\Sunra\PhpSimple\simplehtmldom_1_5\simple_html_dom.php` like [this](https://github.com/sunra/php-simple-html-dom-parser/issues/59)

## Usage
```php
require "vendor/autoload.php";
use MalScraper\MalScraper;

$myMalScraper = new MalScraper();
```
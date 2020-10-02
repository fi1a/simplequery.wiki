Устанавливает контекст (\DOMDocument).

## Пример

```php
use Fi1a\SimpleQuery\SimpleQuery;

$dom = new \DOMDocument('1.0', 'Windows=1251');
$dom->loadHTML($html);
$sq = new SimpleQuery();
$sq->setDomDocument($dom);
```
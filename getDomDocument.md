Возвращает контекст (\DOMDocument).

## Пример

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq->getDomDocument()->doctype->name; // "html"
```
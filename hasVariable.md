Возвращает true, если переменная есть.

## Пример

Проверить наличие переменной с ключом "news", предварительно установленный.

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq->setVariable('news', 'body > .content > .news');
$sq->setVariable('title', 'h1');

$sq->hasVariable('news'); // true
```
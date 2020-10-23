Возврашает переменную.

## Пример

Получить переменную с ключом "news", предварительно установленную.

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq->setVariable('news', 'body > .content > .news');
$sq->setVariable('title', 'h1');

$sq->getVariable('news'); // "body > .content > .news"
```
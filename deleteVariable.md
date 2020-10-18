Удаляет переменную.

## Пример

```php
use Fi1a\Collection\Collection;
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$variables = new Collection([
    'news' => 'body > .content > .news',
    'title' => 'h1',
]);
$sq->setVariables($variables);

$sq->hasVariable('news'); // true
$sq->deleteVariable('news');
$sq->hasVariable('news'); // false
```
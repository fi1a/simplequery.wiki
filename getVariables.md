Возвращает все переменные.

## Пример

Получить коллекцию переменных и затем установить ее.

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$variables = $sq->getVariables();
$variables->set('body', '.body');
$sq->setVariables($variables);
$sq->hasVariable('body'); // true
```
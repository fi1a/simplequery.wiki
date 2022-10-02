Возвращает индекс элемента среди выбранных.

## Пример

Получить индекс определенного li элемента в выборке.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>index demo</title>
    </head>
    <body>
        <ul>
            <li id="foo">foo</li>
            <li id="bar">bar</li>
            <li id="baz">baz</li>
        </ul>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('li')->index('#bar'); // 1
```

## jQuery API

[.index()](https://api.jquery.com/index/)
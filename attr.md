Возвращает или устанавливает значение атрибута.

## Пример

Получить и установить значение атрибута title.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>appendTo demo</title>
    </head>
    <body>
        <div class="foo" title="Foo title"></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('.foo')->attr('title'); // Foo title
$sq('.foo')->attr('title', 'Change Foo title');
$sq('.foo')->attr('title'); // Change Foo title
```
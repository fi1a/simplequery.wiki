Вызывает функцию, передавая ключ и значение из коллекции.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>each demo</title>
    </head>
    <body>
        <div></div>
        <div></div>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('div')->each(function ($div, $index) use ($sq) {
    $sq($div)->text($index);
});
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>each demo</title>
    </head>
    <body>
        <div>0</div>
        <div>1</div>
        <div>2</div>
    </body>
</html>
```
Возвращает элемент по ключу.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>get demo</title>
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

$sq($sq('div')->get(0))->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>get demo</title>
    </head>
    <body>
        <div style="color: red;"></div>
        <div></div>
        <div></div>
    </body>
</html>
```
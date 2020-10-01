Поиск используя ХPath селектор.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>xpath demo</title>
    </head>
    <body>
        <p>Hello</p>
        <p><b>cruel</b></p>
        <p>World</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('p')->xpath('descendant-or-self::p/b')->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>xpath demo</title>
    </head>
    <body>
        <p>Hello</p>
        <p><b style="color: red;">cruel</b></p>
        <p>World</p>
    </body>
</html>
```
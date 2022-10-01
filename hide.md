Скрыть выбранные элементы.

## Пример

Скрыть параграф.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>hide demo</title>
    </head>
    <body>
        <p>Hello  2</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->hide();
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>hide demo</title>
    </head>
    <body>
        <p style="display: none;">Hello  2</p>
    </body>
</html>
```

## jQuery API

[.hide()](https://api.jquery.com/hide/)
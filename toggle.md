Показать или скрыть выбранные элементы

## Пример

Показать или скрыть выбранные параграфы.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>toggle demo</title>
    </head>
    <body>
        <p style="display: none;">Hello  1</p>
        <p>Hello  2</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->toggle();
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>toggle demo</title>
    </head>
    <body>
        <p>Hello  1</p>
        <p style="display: none;">Hello  2</p>
    </body>
</html>
```

## jQuery API

[.toggle()](https://api.jquery.com/toggle/)
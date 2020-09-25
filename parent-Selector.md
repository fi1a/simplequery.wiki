Выбирает элемент имеющий дочерние элементы.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>parent demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td>Value 1</td><td></td></tr>
            <tr><td>Value 2</td><td></td></tr>
        </table>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('td:parent')->css('background-color', '#bbbbff');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>parent demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td style="background-color: #bbbbff;">Value 1</td><td></td></tr>
            <tr><td style="background-color: #bbbbff;">Value 2</td><td></td></tr>
        </table>
    </body>
</html>
```

## jQuery API

[:parent Selector](https://api.jquery.com/parent-selector/)
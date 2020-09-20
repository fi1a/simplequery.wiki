Выбирает первый совпавший элемент.

## Пример

Найти первую строку таблицы.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>first demo</title>
    </head>
    <body>
        <table>
            <tr><td>Row 1</td></tr>
            <tr><td>Row 2</td></tr>
            <tr><td>Row 3</td></tr>
        </table>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('tr:first')->css('font-style', 'italic');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>first demo</title>
    </head>
    <body>
        <table>
            <tr style="font-style: italic;"><td>Row 1</td></tr>
            <tr><td>Row 2</td></tr>
            <tr><td>Row 3</td></tr>
        </table>
    </body>
</html>
```

## jQuery API

[:first Selector](https://api.jquery.com/first-selector/)
Выбирает четные элементы.

## Пример

Найти четные строки таблицы (индекс 0, 2, 4 и т.д.).

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>even demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td>Row with Index #0</td></tr>
            <tr><td>Row with Index #1</td></tr>
            <tr><td>Row with Index #2</td></tr>
            <tr><td>Row with Index #3</td></tr>
        </table>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('tr:even')->css('background-color', '#bbf');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>even demo</title>
    </head>
    <body>
        <table border="1">
            <tr style="background-color: #bbf;"><td>Row with Index #0</td></tr>
            <tr><td>Row with Index #1</td></tr>
            <tr style="background-color: #bbf;"><td>Row with Index #2</td></tr>
            <tr><td>Row with Index #3</td></tr>
        </table>
    </body>
</html>
```

## jQuery API

[:even Selector](https://api.jquery.com/even-selector/)
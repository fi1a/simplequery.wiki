Выбирает нечетные элементы.

## Пример

Найти нечетные строки таблиц(индекс 1, 3, 5 и т.д.).

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>odd demo</title>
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
$sq('tr:odd')->css('background-color', '#bbbbff');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>odd demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td>Row with Index #0</td></tr>
            <tr style="background-color: #bbbbff;"><td>Row with Index #1</td></tr>
            <tr><td>Row with Index #2</td></tr>
            <tr style="background-color: #bbbbff;"><td>Row with Index #3</td></tr>
        </table>
    </body>
</html>
```

## jQuery API

[:odd Selector](https://api.jquery.com/odd-selector/)
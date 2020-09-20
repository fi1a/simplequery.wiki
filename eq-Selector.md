Выбрать элемент с указанным индексом.

## Пример

Найти тег td с индексом равным 2-м.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>eq demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td>TD #0</td><td>TD #1</td><td>TD #2</td></tr>
            <tr><td>TD #3</td><td>TD #4</td><td>TD #5</td></tr>
            <tr><td>TD #6</td><td>TD #7</td><td>TD #8</td></tr>
        </table>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('td:eq(2)')->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>eq demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td>TD #0</td><td>TD #1</td><td style="color: red;">TD #2</td></tr>
            <tr><td>TD #3</td><td>TD #4</td><td>TD #5</td></tr>
            <tr><td>TD #6</td><td>TD #7</td><td>TD #8</td></tr>
        </table>
    </body>
</html>
```

## jQuery API

[:eq() Selector](https://api.jquery.com/eq-selector/)
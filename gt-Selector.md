Выбрать все элементы с превышающим индексом.

## Пример

Получить все теги td больше индекса 4.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>gt demo</title>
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
$sq('td:gt(4)')->css('backgroundColor', 'yellow');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>gt demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td>TD #0</td><td>TD #1</td><td>TD #2</td></tr>
            <tr><td>TD #3</td><td>TD #4</td><td style="background-color: yellow;">TD #5</td></tr>
            <tr><td style="background-color: yellow;">TD #6</td><td style="background-color: yellow;">TD #7</td><td style="background-color: yellow;">TD #8</td></tr>
        </table>
    </body>
</html>
```

## jQuery API

[:gt() Selector](https://api.jquery.com/gt-selector/)
 
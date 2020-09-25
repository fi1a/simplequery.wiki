Выбрать все элементы индексом меньшим заданного.

## Пример

Получить колонки таблицы меньше 4-го индекса.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>lt demo</title>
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
$sq('td:lt(4)')->css('backgroundColor', 'yellow');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>lt demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td style="background-color: yellow;">TD #0</td><td style="background-color: yellow;">TD #1</td><td style="background-color: yellow;">TD #2</td></tr>
            <tr><td style="background-color: yellow;">TD #3</td><td>TD #4</td><td>TD #5</td></tr>
            <tr><td>TD #6</td><td>TD #7</td><td>TD #8</td></tr>
        </table> 
    </body>
</html>
```

## jQuery API

[:lt() Selector](https://api.jquery.com/lt-selector/)
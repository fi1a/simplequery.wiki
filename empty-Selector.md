Выбирает все элементы, у которых нет дочерних элементов (включая текстовые узлы).

## Пример

Найти все пустые элементы (не имеющих дочерних элементов или текста).

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>empty demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td>TD #0</td><td></td></tr>
            <tr><td>TD #2</td><td></td></tr>
            <tr><td></td><td>TD#5</td></tr>
        </table>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('td:empty')->text('Was empty!')->css('background', 'rgb(255,220,200)');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>empty demo</title>
    </head>
    <body>
        <table border="1">
            <tr><td>TD #0</td><td style="background: rgb(255,220,200);">Was empty!</td></tr>
            <tr><td>TD #2</td><td style="background: rgb(255,220,200);">Was empty!</td></tr>
            <tr><td style="background: rgb(255,220,200);">Was empty!</td><td>TD#5</td></tr>
        </table>
    </body>
</html>
```

## jQuery API

[:empty Selector](https://api.jquery.com/empty-selector/)
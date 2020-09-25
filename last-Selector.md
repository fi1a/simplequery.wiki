Выбирает последний совпавший элемент.

## Пример

Найти последнюю строку таблицы.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>last demo</title>
    </head>
    <body>
        <table>
            <tr><td>First Row</td></tr>
            <tr><td>Middle Row</td></tr>
            <tr><td>Last Row</td></tr>
        </table>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('tr:last')->css(['backgroundColor' => 'yellow', 'fontWeight' => 'bolder']);
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>last demo</title>
    </head>
    <body>
        <table>
            <tr><td>First Row</td></tr>
            <tr><td>Middle Row</td></tr>
            <tr style="background-color: yellow; font-weight: bolder;"><td>Last Row</td></tr>
        </table>
    </body>
</html>
```
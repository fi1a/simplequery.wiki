Выбирает все элементы, которые являются последними дочерними элементами родителя.

## Пример

Выбирает последний span в каждом div'е.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>last-child demo</title>
    </head>
    <body>
        <div>
            <span>John,</span>
            <span>Karl,</span>
            <span>Brandon,</span>
            <span>Sam</span>
        </div>
        <div>
            <span>Glen,</span>
            <span>Tane,</span>
            <span>Ralph,</span>
            <span>David</span>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('div span:last-child')->css(['color' => 'red', 'fontSize' => '80%']);
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>last-child demo</title>
    </head>
    <body>
        <div>
            <span>John,</span>
            <span>Karl,</span>
            <span>Brandon,</span>
            <span style="color: red; font-size: 80%;">Sam</span>
        </div>
        <div>
            <span>Glen,</span>
            <span>Tane,</span>
            <span>Ralph,</span>
            <span style="color: red; font-size: 80%;">David</span>
        </div>
    </body>
</html>
```

## jQuery API

[:last-child Selector](https://api.jquery.com/last-child-selector/)
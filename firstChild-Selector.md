Выбирает все элементы, которые являются первыми дочерними элементами родителя.

## Пример

Найти первый тег span в каждом div.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>first-child demo</title>
    </head>
    <body>
        <div>
            <span>John,</span>
            <span>Karl,</span>
            <span>Brandon</span>
        </div>
        <div>
            <span>Glen,</span>
            <span>Tane,</span>
            <span>Ralph</span>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('div span:first-child')->css('text-decoration', 'underline');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>first-child demo</title>
    </head>
    <body>
        <div>
            <span style="text-decoration: underline;">John,</span>
            <span>Karl,</span>
            <span>Brandon</span>
        </div>
        <div>
            <span style="text-decoration: underline;">Glen,</span>
            <span>Tane,</span>
            <span>Ralph</span>
        </div>
    </body>
</html>
```

## jQuery API

[:first-child Selector](https://api.jquery.com/first-child-selector/)
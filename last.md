Вернуть последний элемент.

## Пример

Выделить последний элемент в списке.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>last demo</title>
    </head>
    <body>
        <ul>
            <li>Look:</li>
            <li>This is some text in a list.</li>
            <li>This is a note about it.</li>
            <li>This is another note about it.</li>
        </ul>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('ul li')->last()->css('background-color', 'yellow');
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
        <ul>
            <li>Look:</li>
            <li>This is some text in a list.</li>
            <li>This is a note about it.</li>
            <li style="background-color: yellow;">This is another note about it.</li>
        </ul>
    </body>
</html>
```

## jQuery API

[.last()](https://api.jquery.com/last/)
Получить первый элемент.

## Пример

Задать стили первому элементу в списке.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>first demo</title>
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

$sq('ul li')
    ->first()
    ->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>first demo</title>
    </head>
    <body>
        <ul>
            <li style="color: red;">Look:</li>
            <li>This is some text in a list.</li>
            <li>This is a note about it.</li>
            <li>This is another note about it.</li>
        </ul> 
    </body>
</html>
```

## jQuery API

[.first()](https://api.jquery.com/first/)
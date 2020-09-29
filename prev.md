Получить предыдущий элемент. Если предоставлен селектор, он извлекает предыдущий элемент только в том случае, если он соответствует этому селектору.

## Пример

Найти предыдущий элемент div'а.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prev demo</title>
    </head>
    <body>
        <div><span>has child</span></div>
        <div id="start"></div>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('#start')->prev()->css('background', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prev demo</title>
    </head>
    <body>
        <div style="background: red;"><span>has child</span></div>
        <div id="start"></div>
        <div></div>
    </body>
</html>
```

## jQuery API

[.prev()](https://api.jquery.com/prev/)
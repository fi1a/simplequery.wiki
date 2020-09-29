Удалить атрибут у набора элементов.

## Пример

Удалить атрибут "title".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>removeAttr demo</title>
    </head>
    <body>
        <input type="text" title="hello there">
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('input')->removeAttr('title');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>removeAttr demo</title>
    </head>
    <body>
        <input type="text">
    </body>
</html>
```

## jQuery API

[.removeAttr()](https://api.jquery.com/removeAttr/)
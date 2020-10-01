Обернуть структуру вокруг всех элементов.

## Пример

Обернуть все параграфы одним div'м.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>wrapAll demo</title>
    </head>
    <body>
        <p>Hello</p>
        <p>cruel</p>
        <p>World</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->wrapAll('<div/>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>wrapAll demo</title>
    </head>
    <body>
        <div><p>Hello</p><p>cruel</p><p>World</p></div>
        
        
    </body>
</html>
```

## jQuery API

[.wrapAll()](https://api.jquery.com/wrapAll/)
Удалите все дочерние узлы элементов из DOM.

## Пример

```html
<!doctype html>
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>empty demo</title>
    </head>
    <body>
        <p>
          Hello, <span>Person</span> <em>and person</em>.
        </p> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->empty();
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
        <p></p> 
    </body>
</html>
```

## jQuery API

[.empty()](https://api.jquery.com/empty/)
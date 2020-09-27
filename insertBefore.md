Вставить каждый элемент до цели.

## Пример

Вставить все параграфы до элемента с id равным "foo".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>insertBefore demo</title>
    </head>
    <body>
        <div id="foo">FOO!</div>
        <p> is what I said... </p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->insertBefore('#foo');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>insertBefore demo</title>
    </head>
    <body>
        <p> is what I said... </p><div id="foo">FOO!</div>
        
    </body>
</html>
```

## jQuery API

[.insertBefore()](https://api.jquery.com/insertBefore/)
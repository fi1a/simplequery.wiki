Вставить каждый элемент после цели.

## Пример

Вставить все параграфы после элемента с id равным "foo".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>insertAfter demo</title>
    </head>
    <body>
        <p> is what I said... </p>
        <div id="foo">FOO!</div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->insertAfter('#foo');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>insertAfter demo</title>
    </head>
    <body>
        
        <div id="foo">FOO!</div>
    <p> is what I said... </p></body>
</html>
```

## jQuery API

[.insertAfter()](https://api.jquery.com/insertAfter/)
Добавление элемента в начало к указанной цели.

## Пример

Добавить в начало все span'ы к элементу с идентификатором "foo".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prependTo demo</title>
    </head>
    <body>
        <div id="foo">FOO!</div>
        <span>I have something to say... </span>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('span')->prependTo('#foo');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prependTo demo</title>
    </head>
    <body>
        <div id="foo"><span>I have something to say... </span>FOO!</div>
        
    </body>
</html>
```

## jQuery API

[.prependTo()](https://api.jquery.com/prependTo/)
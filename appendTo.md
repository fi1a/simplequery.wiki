Вставить набор элементов к указанной цели.

## Пример

Добавить все span'ы к элементу с id="foo".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>appendTo demo</title>
    </head>
    <body>
        <span>I have nothing more to say... </span>
        <div id="foo">FOO! </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('span')->appendTo('#foo');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>appendTo demo</title>
    </head>
    <body>
        
        <div id="foo">FOO! <span>I have nothing more to say... </span></div>
    </body>
</html>
```

## jQuery API

[.appendTo()](https://api.jquery.com/appendTo/)
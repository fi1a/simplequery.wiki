Возвращает все дочерние элементы, в том числе и текст.

## Пример

Обернуть все содержимое тега "p" тегами "b".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>contents demo</title>
    </head>
    <body>
        <p>Hello <a href="https://johnresig.com/">John</a>, how are you doing?</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->contents()->wrap('<b></b>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>contents demo</title>
    </head>
    <body>
        <p><b>Hello </b><b><a href="https://johnresig.com/">John</a></b><b>, how are you doing?</b></p>
    </body>
</html>
```

## jQuery API

[.contents()](https://api.jquery.com/contents/)
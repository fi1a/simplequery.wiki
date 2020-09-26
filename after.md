Добавить, после каждого элемента в наборе элементов.

## Пример

Добавить HTML после всех тегов p.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>after demo</title>
    </head>
    <body>
        <p>I would like to say: </p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->after('<b>Hello</b>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>after demo</title>
    </head>
    <body>
        <p>I would like to say: </p>
    <b>Hello</b></body>
</html>
```

## jQuery API

[.after()](https://api.jquery.com/after/)
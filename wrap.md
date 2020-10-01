Обернуть структуру вокруг каждого элемента.

## Пример

Обернуть параграфы тегами div.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>wrap demo</title>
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

$sq('p')->wrap('<div/>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>wrap demo</title>
    </head>
    <body>
        <div><p>Hello</p></div>
        <div><p>cruel</p></div>
        <div><p>World</p></div>
    </body>
</html>
```

## jQuery API

[.wrap()](https://api.jquery.com/wrap/)
Добавить перед каждым элементом в наборе.

## Пример

Добавить HTML до всех параграфов.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>before demo</title>
    </head>
    <body>
        <p> is what I said...</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->before('<b>Hello</b>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>before demo</title>
    </head>
    <body>
        <b>Hello</b><p> is what I said...</p>
    </body>
</html>
```

## jQuery API

[.before()](https://api.jquery.com/before/)
Удаляет родительский элемент и помещает на его место.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>unwrap demo</title>
    </head>
    <body>
        <div><p>Hello</p></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->unwrap();
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>unwrap demo</title>
    </head>
    <body>
        <p>Hello</p>
    </body>
</html>
```

## jQuery API

[.unwrap()](https://api.jquery.com/unwrap/)
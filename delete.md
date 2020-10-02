Удаляет элемент по ключу.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>delete demo</title>
    </head>
    <body>
        <div></div>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$div = $sq('div');
$div->delete(1);
$div->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>delete demo</title>
    </head>
    <body>
        <div style="color: red;"></div>
        <div></div>
    </body>
</html>
```
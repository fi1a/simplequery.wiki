Устанавливает значение по ключу.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>set demo</title>
    </head>
    <body>
        <div></div>
        <div></div>
        <p></p>
        <p></p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$p = $sq('p');
$p->set(1, $sq('div')->get(0));
$p->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>set demo</title>
    </head>
    <body>
        <div style="color: red;"></div>
        <div></div>
        <p style="color: red;"></p>
        <p></p>
    </body>
</html>
```
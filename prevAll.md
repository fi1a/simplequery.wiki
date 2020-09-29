Выбрать все предыдущие элементы.

## Пример

Найти все предыдущие элементы последнего div'а.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prevAll demo</title>
    </head>
    <body>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')->last()->prevAll()->addClass('before');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prevAll demo</title>
    </head>
    <body>
        <div class="before"></div>
        <div class="before"></div>
        <div class="before"></div>
        <div></div>
    </body>
</html>
```

## jQuery API

[.prevAll()](https://api.jquery.com/prevAll/)
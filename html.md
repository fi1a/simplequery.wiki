Возвращает HTML первого элемента или установит содержимое HTML для каждого элемента.

## Пример

Получить html из div'а с id равным "source" и задать html div'у с id равным "target".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>html demo</title>
    </head>
    <body>
        <div id="source"><p>Source <b>DIV</b></p></div>
        <div id="target"><p>Target <b>DIV</b></p></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('#target')->html($sq('#source')->html());
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>html demo</title>
    </head>
    <body>
        <div id="source"><p>Source <b>DIV</b></p></div>
        <div id="target"><p>Source <b>DIV</b></p></div>
    </body>
</html>
```

## jQuery API

[.html()](https://api.jquery.com/html/)
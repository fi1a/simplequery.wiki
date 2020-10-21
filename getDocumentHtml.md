Возвращает html документа или общий html наборов.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>getDocumentHtml demo</title>
    </head>
    <body>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('div')->css('border', '3px solid red');

echo $sq->getDocumentHtml(); // ...
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>getDocumentHtml demo</title>
    </head>
    <body>
        <div style="border: 3px solid red;"></div>
    </body>
</html>
```
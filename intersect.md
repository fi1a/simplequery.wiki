Возвращает пересечение элементов.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>intersect demo</title>
    </head>
    <body>
        <div class="foo"></div>
        <div class="bar"></div>
        <div class="foo bar"></div>
        <div class="bar"></div>
        <div class="foo"></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$fooDivs = $sq('.foo');
$barDivs = $sq('.bar');
$fooDivs->intersect($barDivs)->css('border', '3px solid red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>intersect demo</title>
    </head>
    <body>
        <div class="foo"></div>
        <div class="bar"></div>
        <div class="foo bar" style="border: 3px solid red;"></div>
        <div class="bar"></div>
        <div class="foo"></div>
    </body>
</html>
```
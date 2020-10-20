Объединяет элементы.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>merge demo</title>
    </head>
    <body>
        <div class="foo"></div>
        <div class="bar"></div>
        <div class="bar"></div>
        <div class="bar"></div>
        <div class="foo"></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$fooDivs = $sq('.foo:first');
$barDivs = $sq('.bar:last');
$fooDivs->merge($barDivs)->css('border', '3px solid red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>merge demo</title>
    </head>
    <body>
        <div class="foo" style="border: 3px solid red;"></div>
        <div class="bar"></div>
        <div class="bar"></div>
        <div class="bar" style="border: 3px solid red;"></div>
        <div class="foo"></div>
    </body>
</html>
```
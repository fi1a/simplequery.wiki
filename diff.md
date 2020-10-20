Возвращает расходящиеся элементы.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>diff demo</title>
    </head>
    <body>
        <div class="not-that"></div>
        <div></div>
        <div class="not-that"></div>
        <div></div>
        <div class="not-that"></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$allDivs = $sq('div');
$divs = $sq('div.not-that');
$allDivs->diff($divs)->css('border', '3px solid red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>diff demo</title>
    </head>
    <body>
        <div class="not-that"></div>
        <div style="border: 3px solid red;"></div>
        <div class="not-that"></div>
        <div style="border: 3px solid red;"></div>
        <div class="not-that"></div>
    </body>
</html>
```
Определяет наличие класса у элемента.

## Пример

Проверить наличие класса "selected" у параграфов.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>hasClass demo</title>
    </head>
    <body>
        <p>This paragraph is black and is the first paragraph.</p>
        <p class="selected">This paragraph is red and is the second paragraph.</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')
    ->map(function ($index, $element) use ($sq) {
        return $sq($element)->hasClass('selected');
    })->getArrayCopy(); // [false, true,]
```

## jQuery API

[.hasClass()](https://api.jquery.com/hasClass/)
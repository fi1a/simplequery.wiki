Выбирает все одноуровневые элементы, которые следуют после элемента «prev», имеют одного и того же родителя и соответствуют фильтрующему селектору.

## Пример

Выбирает все div'ы, которые следуют после элемента с id равным "prev".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>next siblings demo</title>
    </head>
    <body>
        <div>div (doesn\'t match since before #prev)</div>
        <span id="prev">span#prev</span>
        <div>div sibling</div>
        <div>div sibling <div id="small">div niece</div></div>
        <span>span sibling (not div)</span>
        <div>div sibling</div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('#prev ~ div')->css('border', '3px groove blue');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>next siblings demo</title>
    </head>
    <body>
        <div>div (doesn't match since before #prev)</div>
        <span id="prev">span#prev</span>
        <div style="border: 3px groove blue;">div sibling</div>
        <div style="border: 3px groove blue;">div sibling <div id="small">div niece</div></div>
        <span>span sibling (not div)</span>
        <div style="border: 3px groove blue;">div sibling</div>
    </body>
</html>
```

## jQuery API

[Next Siblings Selector (“prev ~ siblings”)](https://api.jquery.com/next-siblings-selector/)
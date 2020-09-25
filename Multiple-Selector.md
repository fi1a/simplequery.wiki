Выбирает результаты всех указанных селекторов.

## Пример

Найти элементы подходящие под все три селектора.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>multiple demo</title>
    </head>
    <body>
        <div>div</div>
        <p class="myClass">p class="myClass"</p>
        <p class="notMyClass">p class="notMyClass"</p>
        <span>span</span>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('div, span, p.myClass')->css('border', '3px solid red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>multiple demo</title>
    </head>
    <body>
        <div style="border: 3px solid red;">div</div>
        <p class="myClass" style="border: 3px solid red;">p class="myClass"</p>
        <p class="notMyClass">p class="notMyClass"</p>
        <span style="border: 3px solid red;">span</span>
    </body>
</html>
```

## jQuery API

[Multiple Selector (“selector1, selector2, selectorN”)](https://api.jquery.com/multiple-selector/)
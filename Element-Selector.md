Выбирает все элементы с заданным именем тега.

## Пример

Найти все теги div.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>element demo</title>
    </head>
    <body>
        <div>DIV1</div>
        <div>DIV2</div>
        <span>SPAN</span>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('div')->css('border', '9px solid red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>element demo</title>
    </head>
    <body>
        <div style="border: 9px solid red;">DIV1</div>
        <div style="border: 9px solid red;">DIV2</div>
        <span>SPAN</span>
    </body>
</html>
```

## jQuery API

[Element Selector (“element”)](https://api.jquery.com/element-selector/)
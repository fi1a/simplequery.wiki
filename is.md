Проверить элементы по селектору, элементу или объекту SimpleQuery и вернуть true, если хотя бы один из этих элементов соответствует заданным условиям.

## Пример

Выбрать div'ы и проверить на соответствие селектору.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>is demo</title>
    </head>
    <body>
        <div></div>
        <div class="blue"></div>
        <div></div>
        <div class="red"></div>
        <div><br/><span>Peter</span></div>
        <div class="blue"></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')->eq(0)->is('.blue'); // false
$sq('div')->eq(1)->is('.blue'); // true

$sq('div')->eq(0)->is('.blue, .red'); // false
$sq('div')->eq(3)->is('.blue, .red'); // true
$sq('div')->eq(3)->is('.blue,.red'); // true

$sq('div')->eq(0)->is(':contains("Peter")'); // false
$sq('div')->eq(4)->is(':contains("Peter")'); // true
```

## jQuery API

[.is()](https://api.jquery.com/is/)

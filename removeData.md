Удалить данные у набора элементов.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>removeData demo</title>
    </head>
    <body>
        <div>value1 before creation: <span></span></div>
        <div>value1 after creation: <span></span></div>
        <div>value1 after removal: <span></span></div>
        <div>value2 after removal: <span></span></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('span')->eq(0)->text($sq('div')->data('test1'));
$sq('div')->data('test1', 'VALUE-1');
$sq('div')->data('test2', 'VALUE-2');
$sq('span')->eq(1)->text($sq('div')->data('test1'));
$sq('div')->removeData('test1');
$sq('span')->eq(2)->text($sq('div')->data('test1'));
$sq('span')->eq(3)->text($sq('div')->data('test2'));
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>removeData demo</title>
    </head>
    <body>
        <div data-test2="VALUE-2">value1 before creation: <span></span></div>
        <div data-test2="VALUE-2">value1 after creation: <span>VALUE-1</span></div>
        <div data-test2="VALUE-2">value1 after removal: <span></span></div>
        <div data-test2="VALUE-2">value2 after removal: <span>VALUE-2</span></div>
    </body>
</html>
```

## jQuery API

[.removeData()](https://api.jquery.com/removeData/)
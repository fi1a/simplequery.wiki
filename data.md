Сохранить данные, связанные с элементами, или вернуть значение данных для первого элемента.

## Примеры

### Пример 1

Установить и затем получить данные у div элемента.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>data demo</title>
    </head>
    <body>
        <div>
            The values stored were
            <span></span>
            and
            <span></span>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')->data('test', ['first' => 16, 'last' => 'pizza!']);
$sq('span')->first()->text($sq('div')->data('test')['first']);
$sq('span')->last()->text($sq('div')->data('test')['last']);
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>data demo</title>
    </head>
    <body>
        <div data-test='{"first":16,"last":"pizza!"}'>
            The values stored were
            <span>16</span>
            and
            <span>pizza!</span>
        </div>
    </body>
</html>
```

### Пример 2

Пример установки и получения значений.

```php
$sq = new SimpleQuery();

$element = $sq('&lt;span/&gt;');
$element->data('foo'); // null
$element->data(); // []

$element->data('foo', 42); // null
$element->data('foo'); // 42
$element->data(); // ['foo' => 42,]
```

## jQuery API

[.data()](https://api.jquery.com/data/)


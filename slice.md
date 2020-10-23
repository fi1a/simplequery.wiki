Возвращает набор элементов, заданного диапазоном индексов.

## Пример

Выбрать div'ы со 2-го по 5-ый.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>slice demo</title>
    </head>
    <body>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')->slice(2, 5)->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>slice demo</title>
    </head>
    <body>
        <div></div>
        <div></div>
        <div style="color: red;"></div>
        <div style="color: red;"></div>
        <div style="color: red;"></div>
        <div style="color: red;"></div>
        <div></div>
        <div></div>
        <div></div> 
    </body>
</html>
```

## jQuery API

[.slice()](https://api.jquery.com/slice/)
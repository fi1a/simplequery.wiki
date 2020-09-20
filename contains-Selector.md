Выбрать все элементы содержащие текст.

## Пример

Найти все теги div содержащие "John".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>contains demo</title>
    </head>
    <body>
        <div>John Resig</div>
        <div>George Martin</div>
        <div>Malcom John Sinclair</div>
        <div>J. Ohn</div> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$input = $sq('div:contains("John")')->css('text-decoration', 'underline');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>contains demo</title>
    </head>
    <body>
        <div style="text-decoration: underline;">John Resig</div>
        <div>George Martin</div>
        <div style="text-decoration: underline;">Malcom John Sinclair</div>
        <div>J. Ohn</div> 
    </body>
</html>
```

## jQuery API

[:contains() Selector](https://api.jquery.com/contains-selector/)
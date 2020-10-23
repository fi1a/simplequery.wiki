Сократить набор элементов до тех, которые соответствуют селектору.

## Пример

Поменять цвет всем div'м, затем добавить border тем которые имеют класс "middle".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>filter demo</title>
    </head>
    <body>
        <div></div>
        <div class="middle"></div>
        <div class="middle"></div>
        <div class="middle"></div>
        <div class="middle"></div>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')
    ->css('background', '#c8ebcc')
    ->filter('.middle')
    ->css('border-color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>filter demo</title>
    </head>
    <body>
        <div style="background: #c8ebcc;"></div>
        <div class="middle" style="background: #c8ebcc; border-color: red;"></div>
        <div class="middle" style="background: #c8ebcc; border-color: red;"></div>
        <div class="middle" style="background: #c8ebcc; border-color: red;"></div>
        <div class="middle" style="background: #c8ebcc; border-color: red;"></div>
        <div style="background: #c8ebcc;"></div>
    </body>
</html>
```

## jQuery API

[.filter()](https://api.jquery.com/filter/)
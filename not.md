Убрать элементы, соответствующие селектору.

## Пример

Добавить border к div'ам не имеющим класс "green" и не имеющим идентификатор "blueone".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>not demo</title>
    </head>
    <body>
        <div></div>
        <div id="blueone"></div>
        <div></div>
        <div class="green"></div>
        <div class="green"></div>
        <div class="gray"></div>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')->not('.green, #blueone')->css('border-color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>not demo</title>
    </head>
    <body>
        <div style="border-color: red;"></div>
        <div id="blueone"></div>
        <div style="border-color: red;"></div>
        <div class="green"></div>
        <div class="green"></div>
        <div class="gray" style="border-color: red;"></div>
        <div style="border-color: red;"></div>
    </body>
</html>
```

## jQuery API

[.not( selector )](https://api.jquery.com/not/)
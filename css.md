Получить значение свойства стиля для первого элемента или установить одно или несколько свойств CSS для каждого элемента.

## Пример 1

Установить цвет всем параграфам.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>css demo</title>
    </head>
    <body> 
        <p>Just roll the mouse over me.</p>
        <p>Or me to see a color change.</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>css demo</title>
    </head>
    <body> 
        <p style="color: red;">Just roll the mouse over me.</p>
        <p style="color: red;">Or me to see a color change.</p>
    </body>
</html>
```

## Пример 2

Получить стили.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>css demo</title>
    </head>
    <body> 
        <p style="display: block; background-color: red;">Just roll the mouse over me.</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->css(); // ['display' => 'block', 'backgroundColor' => 'red']
```

## jQuery API

[.css()](https://api.jquery.com/css/)
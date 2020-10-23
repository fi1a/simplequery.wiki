Селектор позволяет выбрать все элементы.

## Примеры

### Пример 1

Найти все элементы, включая (html, head, body).

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>all demo</title>
    </head>
    <body>
        <div>DIV</div>
        <span>SPAN</span>
        <p>P <button>Button</button></p> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$elements = $sq('*')->css('border', '3px solid red');
$elementCount = count($elements);
$sq('body')->prepend('<h3>' . $elementCount . ' elements found</h3>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en" style="border: 3px solid red;">
    <head style="border: 3px solid red;">
        <meta charset="utf-8" style="border: 3px solid red;">
        <title style="border: 3px solid red;">all demo</title>
    </head>
    <body style="border: 3px solid red;"><h3>9 elements found</h3>
        <div style="border: 3px solid red;">DIV</div>
        <span style="border: 3px solid red;">SPAN</span>
        <p style="border: 3px solid red;">P <button style="border: 3px solid red;">Button</button></p> 
    </body>
</html>
```

### Пример 2

Найти все элементы внутри body.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>all demo</title>
    </head>
    <body>
        <div>DIV</div>
        <span>SPAN</span>
        <p>P <button>Button</button></p> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$elements = $sq('body')->find('*')->css('border', '3px solid red');
$elementCount = count($elements);
$sq('body')->prepend('<h3>' . $elementCount . ' elements found</h3>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>all demo</title>
    </head>
    <body><h3>4 elements found</h3>
        <div style="border: 3px solid red;">DIV</div>
        <span style="border: 3px solid red;">SPAN</span>
        <p style="border: 3px solid red;">P <button style="border: 3px solid red;">Button</button></p> 
    </body>
</html>
```

## jQuery API

[All Selector (“*”)](https://api.jquery.com/all-selector/)
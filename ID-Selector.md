Выбирает один элемент с заданным атрибутом id.

## Пример

Выбрать элемент с идентификатором "myDiv".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>id demo</title>
    </head>
    <body>
        <div id="notMe"><p>id="notMe"</p></div>
        <div id="myDiv">id="myDiv"</div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('#myDiv')->css('border', '3px solid red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>id demo</title>
    </head>
    <body>
        <div id="notMe"><p>id="notMe"</p></div>
        <div id="myDiv" style="border: 3px solid red;">id="myDiv"</div>
    </body>
</html>
```

## jQuery API

[ID Selector (“#id”)](https://api.jquery.com/id-selector/)
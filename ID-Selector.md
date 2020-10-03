Выбирает один элемент с заданным атрибутом id.

## Примеры

### Пример 1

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

### Пример 2

Выбрать элемент с идентификатором равным "myID.entry[1]".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>id demo</title>
    </head>
    <body>
        <div id="myID.entry[0]">id="myID.entry[0]"</div>
        <div id="myID.entry[1]">id="myID.entry[1]"</div>
        <div id="myID.entry[2]">id="myID.entry[2]"</div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('#myID\.entry\[1\]')->css('border', '3px solid red');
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
        <div id="myID.entry[0]">id="myID.entry[0]"</div>
        <div id="myID.entry[1]" style="border: 3px solid red;">id="myID.entry[1]"</div>
        <div id="myID.entry[2]">id="myID.entry[2]"</div>
    </body>
</html>
```

## jQuery API

[ID Selector (“#id”)](https://api.jquery.com/id-selector/)
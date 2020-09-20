Выбирает все элементы с указанным классом.

## Примеры

### Пример 1

Найти все элементы с классом "myClass".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>class demo</title>
    </head>
    <body>
        <div class="notMe">div class="notMe"</div>
        <div class="myClass">div class="myClass"</div>
        <span class="myClass">span class="myClass"</span>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('.myClass')->css('border', '3px solid red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>class demo</title>
    </head>
    <body>
        <div class="notMe">div class="notMe"</div>
        <div class="myClass" style="border: 3px solid red;">div class="myClass"</div>
        <span class="myClass" style="border: 3px solid red;">span class="myClass"</span>
    </body>
</html>
```

### Пример 2

Найти все элементы с классом "myClass" и "otherclass".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>class demo</title>
    </head>
    <body>
        <div class="notMe">div class="notMe"</div>
        <div class="myClass otherclass">div class="myClass"</div>
        <span class="myClass">span class="myClass"</span>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('.myClass.otherclass')->css('border', '3px solid red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>class demo</title>
    </head>
    <body>
        <div class="notMe">div class="notMe"</div>
        <div class="myClass otherclass" style="border: 3px solid red;">div class="myClass"</div>
        <span class="myClass">span class="myClass"</span>
    </body>
</html>
```

## jQuery API

[Class Selector (“.class”)](https://api.jquery.com/class-selector/)
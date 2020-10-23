Выбирает элементы, которые либо не имеют указанного атрибута, либо имеют указанный атрибут, но не имеют определенного значения.

## Пример

Найти все input, которые не имеют в атрибуте name значение "newsletter" и добавить текст после span.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeNotEqual demo</title>
    </head>
    <body>
        <div>
            <input type="radio" name="newsletter" value="Hot Fuzz">
            <span>name is newsletter</span>
        </div>
        <div>
            <input type="radio" value="Cold Fusion">
            <span>no name</span>
        </div>
        <div>
            <input type="radio" name="accept" value="Evil Plans">
            <span>name is accept</span>
        </div> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('input[name!="newsletter"]')->next()->append('<b>; not newsletter</b>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeNotEqual demo</title>
    </head>
    <body>
        <div>
            <input type="radio" name="newsletter" value="Hot Fuzz">
            <span>name is newsletter</span>
        </div>
        <div>
            <input type="radio" value="Cold Fusion">
            <span>no name<b>; not newsletter</b></span>
        </div>
        <div>
            <input type="radio" name="accept" value="Evil Plans">
            <span>name is accept<b>; not newsletter</b></span>
        </div> 
    </body>
</html>
```

## jQuery API

[Attribute Not Equal Selector [name!=”value”]](https://api.jquery.com/attribute-not-equal-selector/)
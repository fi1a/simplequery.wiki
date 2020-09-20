Выбирает элементы, которые имеют указанный атрибут со значением, содержащим данную подстроку.

## Пример

Найти все input с атрибутом name, содержащим «man», и установить значение.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeContains demo</title>
    </head>
    <body>
        <input name="man-news">
        <input name="milkman">
        <input name="letterman2">
        <input name="newmilk">
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('input[name*="man"]')->val('has man in it!');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeContains demo</title>
    </head>
    <body>
        <input name="man-news" value="has man in it!">
        <input name="milkman" value="has man in it!">
        <input name="letterman2" value="has man in it!">
        <input name="newmilk">
    </body>
</html>
```

## jQuery API

[Attribute Contains Selector [name*=”value”]](https://api.jquery.com/attribute-contains-selector/)
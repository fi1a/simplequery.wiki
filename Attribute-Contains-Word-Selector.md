Выбирает элементы, которые имеют указанный атрибут со значением, содержащим заданное слово, разделенное пробелами.

## Пример

Найти все input с атрибутом name, содержащим слово «man», и установить значение.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeContainsWord demo</title>
    </head>
    <body>
        <input name="man-news">
        <input name="milk man">
        <input name="letterman2">
        <input name="newmilk">
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('input[name~="man"]')->val('mr. man is in it!');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeContainsWord demo</title>
    </head>
    <body>
        <input name="man-news">
        <input name="milk man" value="mr. man is in it!">
        <input name="letterman2">
        <input name="newmilk">
    </body>
</html>
```

## jQuery API

[Attribute Contains Word Selector [name~=”value”]](https://api.jquery.com/attribute-contains-word-selector/)
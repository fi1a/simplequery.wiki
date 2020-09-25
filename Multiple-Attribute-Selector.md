Выбирает элементы с указанными атрибутами.

## Пример

Найти все input'ы имеющие атрибут id и у которых значение атрибута name заканчивается на "man".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeMultiple demo</title>
    </head>
    <body>
        <input id="man-news" name="man-news">
        <input name="milkman">
        <input id="letterman" name="new-letterman">
        <input name="newmilk">
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('input[id][name$="man"]')->val('only this one');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeMultiple demo</title>
    </head>
    <body>
        <input id="man-news" name="man-news">
        <input name="milkman">
        <input id="letterman" name="new-letterman" value="only this one">
        <input name="newmilk">
    </body>
</html>
```

## jQuery API

[Multiple Attribute Selector [name=”value”][name2=”value2″]](https://api.jquery.com/multiple-attribute-selector/)
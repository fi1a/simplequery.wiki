Выбирает элементы, которые имеют указанный атрибут со значением, начинающимся точно с заданной строки.

## Пример

Найти все input, у которых атрибут name начинается с "news" и установить значение у них.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeStartsWith demo</title>
    </head>
    <body>
        <input name="newsletter">
        <input name="milkman">
        <input name="newsboy">
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('input[name^="news"]')->val('news here!');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeStartsWith demo</title>
    </head>
    <body>
        <input name="newsletter" value="news here!">
        <input name="milkman">
        <input name="newsboy" value="news here!">
    </body>
</html>
```

## jQuery API

[Attribute Starts With Selector [name^=”value”]](https://api.jquery.com/attribute-starts-with-selector/)
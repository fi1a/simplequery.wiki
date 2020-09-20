Выбирает элементы, которые имеют указанный атрибут со значением, оканчивающимся точно на заданную строку. При сравнении учитывается регистр.

## Пример

Найти все input с атрибутом name, оканчивающимся на "letter" и установить значение.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeEndsWith demo</title>
    </head>
    <body>
        <input name="newsletter">
        <input name="milkman">
        <input name="jobletter">
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('input[name$="letter"]')->val('a letter');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeEndsWith demo</title>
    </head>
    <body>
        <input name="newsletter" value="a letter">
        <input name="milkman">
        <input name="jobletter" value="a letter">
    </body>
</html>
```

## jQuery API

[Attribute Ends With Selector [name$=”value”]](https://api.jquery.com/attribute-ends-with-selector/)
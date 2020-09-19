Выбирает элементы, которые имеют указанный атрибут со значением, равным заданной строке или начинающимся с этой строки.

## Пример

Найти ссылки у которых атрибут hreflang равный значению en или начинается с него.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeContainsPrefix demo</title>
    </head>
    <body>
        <a href="example.html" hreflang="en">Some text</a>
        <a href="example.html" hreflang="en-UK">Some other text</a>
        <a href="example.html" hreflang="english">will not be outlined</a> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('a[hreflang|="en"]')->css('border', '3px dotted green');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeContainsPrefix demo</title>
    </head>
    <body>
        <a href="example.html" hreflang="en" style="border: 3px dotted green;">Some text</a>
        <a href="example.html" hreflang="en-UK" style="border: 3px dotted green;">Some other text</a>
        <a href="example.html" hreflang="english">will not be outlined</a> 
    </body>
</html>
```

## jQuery API

[Attribute Contains Prefix Selector [name|=”value”]](https://api.jquery.com/attribute-contains-prefix-selector/)
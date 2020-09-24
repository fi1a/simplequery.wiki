Выбирает элементы с указанным атрибутом и любым значением.

## Пример

Отметить все div'ы имеющие атрибут id.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeHas demo</title>
    </head>
    <body>
        <div>no id</div>
        <div id="hey">with id</div>
        <div id="there">has an id</div>
        <div>nope</div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('div[id]')->css('border', '2px dotted blue');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeHas demo</title>
    </head>
    <body>
        <div>no id</div>
        <div id="hey" style="border: 2px dotted blue;">with id</div>
        <div id="there" style="border: 2px dotted blue;">has an id</div>
        <div>nope</div>
    </body>
</html>
```

## jQuery API

[Has Attribute Selector [name]](https://api.jquery.com/has-attribute-selector/)
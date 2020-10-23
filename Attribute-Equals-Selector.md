Выбирает элементы, которые имеют указанный атрибут, точно равный определенному значению.

## Пример

Найти все input со значением "Hot Fuzz" и изменить текст у следующего тега span.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeEquals demo</title>
    </head>
    <body>
        <div>
            <label>
                <input type="radio" name="newsletter" value="Hot Fuzz">
                <span>name?</span>
            </label>
        </div>
        <div>
            <label>
                <input type="radio" name="newsletter" value="Cold Fusion">
                <span>value?</span>
            </label>
        </div>
        <div>
            <label>
                <input type="radio" name="newsletter" value="Evil Plans">
                <span>value?</span>
            </label>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('input[value="Hot Fuzz"]')->next()->text('Hot Fuzz');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>attributeEquals demo</title>
    </head>
    <body>
        <div>
            <label>
                <input type="radio" name="newsletter" value="Hot Fuzz">
                <span>Hot Fuzz</span>
            </label>
        </div>
        <div>
            <label>
                <input type="radio" name="newsletter" value="Cold Fusion">
                <span>value?</span>
            </label>
        </div>
        <div>
            <label>
                <input type="radio" name="newsletter" value="Evil Plans">
                <span>value?</span>
            </label>
        </div>
    </body>
</html>
```

## jQuery API

[Attribute Equals Selector [name=”value”]](https://api.jquery.com/attribute-equals-selector/)
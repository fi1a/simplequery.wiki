Все отмеченные или выбранные элементы.

## Пример

Определить сколько input имеют атрибут checked (отмечены).

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>checked demo</title>
    </head>
    <body>
        <form>
            <p>
                <input type="checkbox" name="newsletter" value="Hourly" checked="checked">
                
                <input type="checkbox" name="newsletter" value="Daily">
                <input type="checkbox" name="newsletter" value="Weekly">
                
                <input type="checkbox" name="newsletter" value="Monthly" checked>
                <input type="checkbox" name="newsletter" value="Yearly">
                
                <input type="radio" name="fruit" value="banana" id="banana" checked>
            </p>
        </form>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$input = $sq('input:checked');
$sq('div')->text(count($input) . (count($input) === 1 ? ' is' : ' are') . ' checked!');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>checked demo</title>
    </head>
    <body>
        <form>
            <p>
                <input type="checkbox" name="newsletter" value="Hourly" checked>
                
                <input type="checkbox" name="newsletter" value="Daily">
                <input type="checkbox" name="newsletter" value="Weekly">
                
                <input type="checkbox" name="newsletter" value="Monthly" checked>
                <input type="checkbox" name="newsletter" value="Yearly">
                
                <input type="radio" name="fruit" value="banana" id="banana" checked>
            </p>
        </form>
        <div>3 are checked!</div>
    </body>
</html>
```

## jQuery API

[:checked Selector](https://api.jquery.com/checked-selector/)
Выбирает все следующие элементы, соответствующие «next», которым непосредственно предшествует элемент «prev».

## Пример

Найти все input'ы следующие за label.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>next adjacent demo</title>
    </head>
    <body>
        <form>
            <label for="name">Name:</label>
            <input name="name" id="name">
            <fieldset>
                <label for="newsletter">Newsletter:</label>
                <input name="newsletter" id="newsletter">
            </fieldset>
        </form>
        <input name="none">
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('label + input')->val('Labeled!');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>next adjacent demo</title>
    </head>
    <body>
        <form>
            <label for="name">Name:</label>
            <input name="name" id="name" value="Labeled!">
            <fieldset>
                <label for="newsletter">Newsletter:</label>
                <input name="newsletter" id="newsletter" value="Labeled!">
            </fieldset>
        </form>
        <input name="none">
    </body>
</html>
```

## jQuery API

[Next Adjacent Selector (“prev + next”)](https://api.jquery.com/next-adjacent-selector/)
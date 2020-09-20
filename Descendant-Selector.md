Выбирает все элементы, которые являются потомками.

## Пример

Отметить все input, являющиеся потомками form, синей точечной рамкой. Отметить желтым фоном input, которые являются потомками fieldset, являющегося потомком form.

```html
<!doctype html>
<html lang="en">
    <head>
    <meta charset="utf-8">
    <title>descendant demo</title>
    </head>
    <body>
        <form>
            <div>Form is surrounded by the green border.</div>
            <label for="name">Child of form:</label>
            <input name="name" id="name">
            <fieldset>
                <label for="newsletter">Grandchild of form, child of fieldset:</label>
                <input name="newsletter" id="newsletter">
            </fieldset>
        </form>
        Sibling to form: <input name="none">
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('form input')->css('border', '2px dotted blue');
$sq('form fieldset input')->css('backgroundColor', 'yellow');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
    <meta charset="utf-8">
    <title>descendant demo</title>
    </head>
    <body>
        <form>
            <div>Form is surrounded by the green border.</div>
            <label for="name">Child of form:</label>
            <input name="name" id="name" style="border: 2px dotted blue;">
            <fieldset>
                <label for="newsletter">Grandchild of form, child of fieldset:</label>
                <input name="newsletter" id="newsletter" style="border: 2px dotted blue; background-color: yellow;">
            </fieldset>
        </form>
        Sibling to form: <input name="none">
    </body>
</html>
```

## jQuery API

[Descendant Selector (“ancestor descendant”)](https://api.jquery.com/descendant-selector/)
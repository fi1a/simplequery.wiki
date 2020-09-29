Получите все элементы на текущим уровне. Если передан селектор - фильтрует результат по нему.

## Пример

Получите все элементы на текущим уровне элемента li с классом "hilite".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>siblings demo</title>
    </head>
    <body>
        <ul>
            <li>One</li>
            <li>Two</li>
            <li class="hilite">Three</li>
            <li>Four</li>
        </ul>
        <ul>
            <li>Five</li>
            <li>Six</li>
            <li>Seven</li>
        </ul>
        <ul>
            <li>Eight</li>
            <li class="hilite">Nine</li>
            <li>Ten</li>
            <li class="hilite">Eleven</li>
        </ul>
        <p>Unique siblings: <b></b></p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$elements = $sq('.hilite')->siblings()->css('color', 'red');
$sq('b')->text(count($elements));
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>siblings demo</title>
    </head>
    <body>
        <ul>
            <li style="color: red;">One</li>
            <li style="color: red;">Two</li>
            <li class="hilite">Three</li>
            <li style="color: red;">Four</li>
        </ul>
        <ul>
            <li>Five</li>
            <li>Six</li>
            <li>Seven</li>
        </ul>
        <ul>
            <li style="color: red;">Eight</li>
            <li class="hilite" style="color: red;">Nine</li>
            <li style="color: red;">Ten</li>
            <li class="hilite" style="color: red;">Eleven</li>
        </ul>
        <p>Unique siblings: <b>7</b></p>
    </body>
</html>
```

## jQuery API

[.siblings()](https://api.jquery.com/siblings/)
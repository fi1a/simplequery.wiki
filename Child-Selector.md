Выбирает все "прямые" дочерние элементы.

## Пример

Отметить все дочерние элементы тега `<ul class="topnav">`.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>child demo</title>
    </head>
    <body>
        <ul class="topnav">
            <li>Item 1</li>
            <li>Item 2
                <ul>
                    <li>Nested item 1</li>
                    <li>Nested item 2</li>
                    <li>Nested item 3</li>
                </ul>
            </li>
            <li>Item 3</li>
        </ul>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('ul.topnav > li')->css('border', '3px double red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>child demo</title>
    </head>
    <body>
        <ul class="topnav">
            <li style="border: 3px double red;">Item 1</li>
            <li style="border: 3px double red;">Item 2
                <ul>
                    <li>Nested item 1</li>
                    <li>Nested item 2</li>
                    <li>Nested item 3</li>
                </ul>
            </li>
            <li style="border: 3px double red;">Item 3</li>
        </ul>
    </body>
</html>
```

## jQuery API

[Child Selector (“parent > child”)](https://api.jquery.com/child-selector/)
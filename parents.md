Выбирает всех родителей набора элементов.

## Пример

Найти все родительские элементы тега b.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>parents demo</title>
    </head>
    <body>
        <div>
            <p>
            <span>
                <b>My parents are: </b>
            </span>
            </p>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$parentEls = implode(', ', $sq('b')->parents()->map(function ($index, $element) use ($sq) {
    /**
     * @var \DOMNode $element
     */
    return $element->nodeName;
})->getArrayCopy());

$sq('b')->append('<strong>' . $parentEls . '</strong>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>parents demo</title>
    </head>
    <body>
        <div>
            <p>
            <span>
                <b>My parents are: <strong>span, p, div, body, html</strong></b>
            </span>
            </p>
        </div>
    </body>
</html>
```

## jQuery API

[.parents()](https://api.jquery.com/parents/)
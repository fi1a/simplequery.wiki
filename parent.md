Возвращает родителей набора элементов.

## Пример

Отобразить родителя каждого тега в body.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>parent demo</title>
    </head>
    <body>body,
        <div>div,
            <span>span, </span>
            <b>b </b>
        </div>
        <p>p,
            <span>span,
                <em>em </em>
            </span>
        </p>
        <div>div,
            <strong>strong,
                <span>span, </span>
                <em>em,
                  <b>b, </b>
                </em>
            </strong>
            <b>b </b>
        </div> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('html > body > *, body')->each(function ($index, $element) use ($sq) {
    /**
     * @var \DOMNode $element
     */
    $parentTag = $sq($element)->parent()->get(0)->nodeName;
    $sq($element)->prepend($parentTag . ' > ');
});
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>parent demo</title>
    </head>
    <body>html &gt; body,
        <div>body &gt; div,
            <span>span, </span>
            <b>b </b>
        </div>
        <p>body &gt; p,
            <span>span,
                <em>em </em>
            </span>
        </p>
        <div>body &gt; div,
            <strong>strong,
                <span>span, </span>
                <em>em,
                  <b>b, </b>
                </em>
            </strong>
            <b>b </b>
        </div> 
    </body>
</html>
```

## jQuery API

[.parent()](https://api.jquery.com/parent/)
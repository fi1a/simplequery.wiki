Заменить каждый элемент с помощью нового содержимого.

## Пример

Заменить кнопку на dev.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>replaceWith demo</title>
    </head>
    <body>
        <button>First</button>
        <button>Second</button>
        <button>Third</button>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('button')->each(function ($index, $button) use ($sq) {
    $sq($button)->replaceWith('<div>' . $sq($button)->text() . '</div>');
});
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>replaceWith demo</title>
    </head>
    <body>
        <div>First</div>
        <div>Second</div>
        <div>Third</div>
    </body>
</html>
```

## jQuery API

[.replaceWith()](https://api.jquery.com/replaceWith/)
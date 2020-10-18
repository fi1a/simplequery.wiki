Вызывает функцию, передавая ключ и значение из коллекции и заменяет элемент результатом.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>map demo</title>
    </head>
    <body>
        <div><p></p></div>
        <div class="target"><p></p></div>
        <div><p></p></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('p')->map(function ($div, $index) use ($sq) {
    $parent = $sq($div)->parent();
    if ($parent->hasClass('target')) {
        return $parent->get(0);
    }

    return $div;
})->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>map demo</title>
    </head>
    <body>
        <div><p style="color: red;"></p></div>
        <div class="target" style="color: red;"><p></p></div>
        <div><p style="color: red;"></p></div>
    </body>
</html>
```
Удалить класс у набора элементов.

## Пример

Удалить класс "blue" у выбранных элементов.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>removeClass demo</title>
    </head>
    <body>
        <p class="blue under">Hello</p>
        <p class="blue under highlight">and</p>
        <p class="blue under">then</p>
        <p class="blue under">Goodbye</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p:even')->removeClass('blue');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>removeClass demo</title>
    </head>
    <body>
        <p class="under">Hello</p>
        <p class="blue under highlight">and</p>
        <p class="under">then</p>
        <p class="blue under">Goodbye</p>
    </body>
</html>
```

## jQuery API

[.removeClass()](https://api.jquery.com/removeClass/)
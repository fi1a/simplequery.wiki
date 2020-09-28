Добавление элемента в начало.

## Пример

Добавить в начало HTML ко всем параграфам.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prepend demo</title>
    </head>
    <body>
        <p> is what was said.</p><b>Hello</b>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->prepend($sq('b'));
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prepend demo</title>
    </head>
    <body>
        <p><b>Hello</b> is what was said.</p>
    </body>
</html>
```

## jQuery API

[.prepend()](https://api.jquery.com/prepend/)
Добавляет указанный класс (классы) к каждому элементу в наборе элементов.

## Пример

Добавить последнему выбранному p класс "selected".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>addClass demo</title>
    </head>
    <body>
        <p>Hello</p>
        <p>and</p>
        <p>Goodbye</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->last()->addClass('selected');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>addClass demo</title>
    </head>
    <body>
        <p>Hello</p>
        <p>and</p>
        <p class="selected">Goodbye</p>
    </body>
</html>
```

## jQuery API

[.addClass()](https://api.jquery.com/addClass/)
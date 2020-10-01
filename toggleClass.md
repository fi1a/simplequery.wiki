Добавить или удалить класс из каждого элемента, в зависимости от наличия класса.

## Пример

Поменять класс "highlight" у параграфов.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>toggleClass demo</title>
    </head>
    <body>
        <p class="blue">Click to toggle</p>
        <p class="blue highlight">highlight</p>
        <p class="blue">on these</p>
        <p class="blue">paragraphs</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->toggleClass('highlight');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>toggleClass demo</title>
    </head>
    <body>
        <p class="blue highlight">Click to toggle</p>
        <p class="blue">highlight</p>
        <p class="blue highlight">on these</p>
        <p class="blue highlight">paragraphs</p>
    </body>
</html>
```

## jQuery API

[.toggleClass()](https://api.jquery.com/toggleClass/)
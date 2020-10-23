Для каждого элемента получить первый элемент, соответствующий селектору для самого элемента и его предков.

## Пример

Найти элементы с классом "bar" и получить первый элемент с классом "foo", соответсвующий самому элементу или его предку.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>closest demo</title>
    </head>
    <body>
        <div class="foo"><b class="bar">B1</b></div>
        <b class="foo bar">B1</b> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('.bar')->closest('.foo')->css('background', 'yellow');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>closest demo</title>
    </head>
    <body>
        <div class="foo" style="background: yellow;"><b class="bar">B1</b></div>
        <b class="foo bar" style="background: yellow;">B1</b> 
    </body>
</html>
```

## jQuery API

[.closest()](https://api.jquery.com/closest/)
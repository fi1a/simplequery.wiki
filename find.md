Получить потомков каждого элемента, отфильтрованных с помощью селектора.

## Пример

Найти все параграфы и в них найти все span.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>find demo</title>
    </head>
    <body>
        <p><span>Hello</span>, how are you?</p>
        <p>Me? I\'m <span>good</span>.</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')
    ->find('span')
    ->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>find demo</title>
    </head>
    <body>
        <p><span style="color: red;">Hello</span>, how are you?</p>
        <p>Me? I'm <span style="color: red;">good</span>.</p>
    </body>
</html>
```

## jQuery API

[.find()](https://api.jquery.com/find/)
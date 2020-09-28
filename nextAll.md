Выбрать все следующие элементы.

## Пример

Получить все div'ы после первого и добавить им класс.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>nextAll demo</title>
    </head>
    <body>
        <div>first</div>
        <div>sibling<div>child</div></div>
        <div>sibling</div>
        <div>sibling</div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')->first()->nextAll()->addClass('after');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>nextAll demo</title>
    </head>
    <body>
        <div>first</div>
        <div class="after">sibling<div>child</div></div>
        <div class="after">sibling</div>
        <div class="after">sibling</div>
    </body>
</html>
```

## jQuery API

[.nextAll()](https://api.jquery.com/nextAll/)
Добавляет элементы в текущий контекст.

## Пример

Найти все div'ы затем добавить p к выбранным div'м.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>add demo</title>
    </head>
    <body>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <p>Added this... (notice no border)</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')
    ->css('border', '2px solid red')
    ->add('p')
    ->css('background', 'yellow');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>add demo</title>
    </head>
    <body>
        <div style="border: 2px solid red; background: yellow;"></div>
        <div style="border: 2px solid red; background: yellow;"></div>
        <div style="border: 2px solid red; background: yellow;"></div>
        <div style="border: 2px solid red; background: yellow;"></div>
        <div style="border: 2px solid red; background: yellow;"></div>
        <div style="border: 2px solid red; background: yellow;"></div>
        <p style="background: yellow;">Added this... (notice no border)</p>
    </body>
</html>
```

## jQuery API

[.add()](https://api.jquery.com/add/)
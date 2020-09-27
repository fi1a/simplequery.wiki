Получить элемент с указанным индексом.

## Пример

Получить div с индексом 2.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>eq demo</title>
    </head>
    <body>
        <div>0</div>
        <div>1</div>
        <div>2</div>
        <div>3</div>
        <div>4</div>
        <div>5</div> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')
    ->eq(2)
    ->css('background', 'yellow');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>eq demo</title>
    </head>
    <body>
        <div>0</div>
        <div>1</div>
        <div style="background: yellow;">2</div>
        <div>3</div>
        <div>4</div>
        <div>5</div> 
    </body>
</html>
```

## jQuery API

[.eq()](https://api.jquery.com/eq/)
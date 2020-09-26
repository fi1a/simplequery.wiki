Получить дочерние элементы каждого элемента в наборе элементов, при необходимости отфильтрованных с помощью селектора.

## Пример

Найти все дочерние элементы родителя с атрибутом id="foo".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>children demo</title>
    </head>
    <body>
        <div id="foo">
            <span>1</span>
            <p>2</p>
            <div>3</div>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('#foo')->children()->css('background', 'yellow');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>children demo</title>
    </head>
    <body>
        <div id="foo">
            <span style="background: yellow;">1</span>
            <p style="background: yellow;">2</p>
            <div style="background: yellow;">3</div>
        </div>
    </body>
</html>
```

## jQuery API

[.children()](https://api.jquery.com/children/)
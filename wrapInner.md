Обернуть структуру вокруг содержимого элементов.

## Пример

Выбрать все параграфы и обернуть тегом b все содержимое.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>wrapInner demo</title>
    </head>
    <body>
        <p>Hello</p>
        <p>cruel</p>
        <p>World</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->wrapInner('<b/>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>wrapInner demo</title>
    </head>
    <body>
        <p><b>Hello</b></p>
        <p><b>cruel</b></p>
        <p><b>World</b></p>
    </body>
</html>
```

## jQuery API

[.wrapInner()](https://api.jquery.com/wrapInner/)
Заменить каждый элемент в наборе.

## Пример

Заменить все параграфы.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>replaceAll demo</title>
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

$sq('<b>Paragraph. </b>')->replaceAll('p');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>replaceAll demo</title>
    </head>
    <body>
        <b>Paragraph. </b>
        <b>Paragraph. </b>
        <b>Paragraph. </b>
    </body>
</html>
```

## jQuery API

[.replaceAll()](https://api.jquery.com/replaceAll/)
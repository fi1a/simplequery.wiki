Возвращает текстовое содержимое первого элемента или установливает текстовое содержимое для каждого элемента.

## Пример

Получить текст из первого параграфа, затем установить текст как html в последний параграф.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>text demo</title>
    </head>
    <body>
        <p><b>Test</b> Paragraph.</p>
        <p></p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$text = $sq('p')->first()->text();
$sq('p')->last()->html($text);
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>text demo</title>
    </head>
    <body>
        <p><b>Test</b> Paragraph.</p>
        <p>Test Paragraph.</p>
    </body>
</html>
```

## jQuery API

[.text()](https://api.jquery.com/text/)
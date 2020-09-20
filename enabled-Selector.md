Выбирает все "активные" элементы.

## Пример

Найти все "активные" input'ы.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>enabled demo</title>
    </head>
    <body>
        <form>
            <input name="email" disabled="disabled">
            <input name="id">
        </form>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq('input:enabled')->val('this is it');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>enabled demo</title>
    </head>
    <body>
        <form>
            <input name="email" disabled>
            <input name="id" value="this is it">
        </form>
    </body>
</html>
```

## jQuery API

[:enabled Selector](https://api.jquery.com/enabled-selector/)
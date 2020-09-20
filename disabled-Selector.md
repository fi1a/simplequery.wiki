Выбирает все "не активные" элементы.

## Пример

Найти все "не активные" input'ы.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>disabled demo</title>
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
$sq('input:disabled')->val('this is it');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>disabled demo</title>
    </head>
    <body>
        <form>
            <input name="email" disabled value="this is it">
            <input name="id">
        </form>
    </body>
</html>
```

## jQuery API

[:disabled Selector](https://api.jquery.com/disabled-selector/)
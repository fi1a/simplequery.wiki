Выбирает все элементы с типом hidden. Не выбирает элементы со style="display: none;" и т.д.

## Пример

Выбрать все input'ы с типом hidden и задать значение.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>hidden demo</title>
    </head>
    <body>
        <form>
            <input type="text">
            <input type="hidden">
            <input type="hidden">
        </form> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq(':hidden')->val('Type is hidden');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>hidden demo</title>
    </head>
    <body>
        <form>
            <input type="text">
            <input type="hidden" value="Type is hidden">
            <input type="hidden" value="Type is hidden">
        </form> 
    </body>
</html>
```

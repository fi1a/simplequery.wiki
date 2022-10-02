Получить набор элементов формы в виде строки.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>serialize demo</title>
    </head>
    <body>
    <form>
        <select name="single">
            <option>Single</option>
            <option>Single2</option>
        </select>
        <select name="multiple" multiple="multiple">
            <option value="Multiple" selected="selected">Multiple</option>
            <option value="Multiple2">Multiple2</option>
            <option value="Multiple3" selected="selected">Multiple3</option>
        </select>
        <br>
        <input type="checkbox" name="check" value="check1" id="ch1">
        <label for="ch1">check1</label>
        <input type="checkbox" name="check" value="check2" checked="checked" id="ch2">
        <label for="ch2">check2</label>
        <input type="radio" name="radio" value="radio1" checked="checked" id="r1">
        <label for="r1">radio1</label>
        <input type="radio" name="radio" value="radio2" id="r2">
        <label for="r2">radio2</label>
    </form>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq(':input')->serialize();
```

Результат:

```php
/*
"multiple%5B0%5D=Multiple&multiple%5B1%5D=Multiple3&check=check2&radio=radio1"
*/
```

## jQuery API

[serialize()](https://api.jquery.com/serialize/)
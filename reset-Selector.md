Выбрать все элементы типа reset.

## Пример

Найти все input'ы с типом "reset".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>reset demo</title>
    </head>
    <body>
        <form>
            <input type="button" value="Input Button">
            <input type="checkbox">
            <input type="file">
            <input type="hidden">
            <input type="image">
            <input type="password">
            <input type="radio">
            <input type="reset">
            <input type="submit">
            <input type="text">
            <select>
                <option>Option</option>
            </select>
            <textarea></textarea>
            <button>Button</button>
        </form>
        <div></div> 
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$inputs = $sq('input:reset')->css(['background' => 'yellow', 'border' => '3px red solid']);
$sq('div')->text('For this type found ' . count($inputs) . '.');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>reset demo</title>
    </head>
    <body>
        <form>
            <input type="button" value="Input Button">
            <input type="checkbox">
            <input type="file">
            <input type="hidden">
            <input type="image">
            <input type="password">
            <input type="radio">
            <input type="reset" style="background: yellow; border: 3px red solid;">
            <input type="submit">
            <input type="text">
            <select>
                <option>Option</option>
            </select>
            <textarea></textarea>
            <button>Button</button>
        </form>
        <div>For this type found 1.</div> 
    </body>
</html>
```

## jQuery API

[:reset Selector](https://api.jquery.com/reset-selector/)
Выбрать все элементы типа text.

## Пример

Найти все input'ы с типом "text".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>text demo</title>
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

$inputs = $sq(':text')->css(['background' => 'yellow', 'border' => '3px red solid']);
$sq('div')->text('For this type found ' . count($inputs) . '.');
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
            <input type="text" style="background: yellow; border: 3px red solid;">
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

[:text Selector](https://api.jquery.com/text-selector/)
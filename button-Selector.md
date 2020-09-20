Выбирает все элементы button и элементы типа button.

## Пример

Найти все input типа button и отметить их.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>button demo</title>
    </head>
    <body>
        <form>
            <fieldset>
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
            </fieldset>
        </form>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$input = $sq(':button')->addClass('marked');
$sq('div')->text('For this type found ' . count($input) . '.');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>button demo</title>
    </head>
    <body>
        <form>
            <fieldset>
                <input type="button" value="Input Button" class="marked">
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
                <button class="marked">Button</button>
            </fieldset>
        </form>
        <div>For this type found 2.</div>
    </body>
</html>
```

## jQuery API

[:button Selector](https://api.jquery.com/button-selector/)
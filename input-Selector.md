Выбирает все input, textarea, select и button элементы.

## Пример

Найти все элементы (input, textarea, select и button).

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>input demo</title>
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
        <div id="messages"></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$allInputs = $sq(':input');
$formChildren = $sq('form > *');
$sq('#messages')->text('Found ' . count($allInputs) . ' inputs and the form has ' . count($formChildren) . ' children.');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>input demo</title>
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
        <div id="messages">Found 13 inputs and the form has 13 children.</div>
    </body>
</html>
```

## jQuery API

[:input Selector](https://api.jquery.com/input-selector/)
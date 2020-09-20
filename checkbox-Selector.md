Выбирает все элементы типа checkbox.

## Пример

Найти все checkbox.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>checkbox demo</title>
    </head>
    <body>
        <form>
            <input type="button" value="Input Button">
            <input type="checkbox">
            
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

$input = $sq('form input:checkbox')
    ->wrap('<span></span>')
    ->parent()
    ->css(['background' => 'yellow', 'border' => '3px red solid']);
$sq('div')->text('For this type found ' . count($input) . '.');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>checkbox demo</title>
    </head>
    <body>
        <form>
            <input type="button" value="Input Button">
            <span style="background: yellow; border: 3px red solid;"><input type="checkbox"></span>
            
            <span style="background: yellow; border: 3px red solid;"><input type="checkbox"></span>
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
        <div>For this type found 2.</div>
    </body>
</html>
```

## jQuery API

[:checkbox Selector](https://api.jquery.com/checkbox-selector/)
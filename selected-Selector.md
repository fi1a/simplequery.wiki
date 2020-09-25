Вернуть все выбранные элементы (selected="selected").

## Пример

Найти все выбранные option.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>selected demo</title>
    </head>
    <body>
        <select name="garden" multiple="multiple">
            <option>Flowers</option>
            <option selected="selected">Shrubs</option>
            <option>Trees</option>
            <option selected="selected">Bushes</option>
            <option>Grass</option>
            <option>Dirt</option>
        </select>
        <div></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$string = '';
foreach ($sq('select option:selected') as $option) {
    $string .= ($string ? ' ' : '') . $sq($option)->text();
}
$sq('div')->text($string);
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>selected demo</title>
    </head>
    <body>
        <select name="garden" multiple>
            <option>Flowers</option>
            <option selected>Shrubs</option>
            <option>Trees</option>
            <option selected>Bushes</option>
            <option>Grass</option>
            <option>Dirt</option>
        </select>
        <div>Shrubs Bushes</div>
    </body>
</html>
```

## jQuery API

[:selected Selector](https://api.jquery.com/selected-selector/)

Получить текущее значение первого элемента или установить значение каждого элемента.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
      <meta charset="utf-8">
      <title>val demo</title>
    </head>
    <body> 
        <select id="single">
          <option value="Single" selected="selected">Single</option>
          <option value="Single2">Single2</option>
        </select>
        <select id="multiple" multiple="multiple">
          <option value="Multiple" selected="selected">Multiple</option>
          <option value="Multiple2">Multiple2</option>
          <option value="Multiple3" selected="selected">Multiple3</option>
        </select>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

echo $sq('#single')->val(); // "Single"
echo $sq('#multiple')->val(); // ["Multiple", "Multiple3"]

$sq('#single')->val('Single2');
echo $sq('#single')->val(); // "Single2"
```

## jQuery API

[.val()](https://api.jquery.com/val/)
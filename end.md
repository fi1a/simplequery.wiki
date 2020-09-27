Конец операции фильтрации в текущей цепочке.

## Пример

Выбрать все параграфы, в них найти все span и вернуть контекст обратно к параграфам.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>end demo</title>
    </head>
    <body>
        <p>
            Hi there <span>how</span> are you <span>doing</span>?
        </p>
        <p>
            This <span>span</span> is one of
            several <span>spans</span> in this
            <span>sentence</span>.
        </p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')
    ->css('background', 'yellow')
    ->find('span')
    ->css('font-style', 'italic')
    ->end()
    ->css('color', 'red');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>end demo</title>
    </head>
    <body>
        <p style="background: yellow; color: red;">
            Hi there <span style="font-style: italic;">how</span> are you <span style="font-style: italic;">doing</span>?
        </p>
        <p style="background: yellow; color: red;">
            This <span style="font-style: italic;">span</span> is one of
            several <span style="font-style: italic;">spans</span> in this
            <span style="font-style: italic;">sentence</span>.
        </p>
    </body>
</html>
```

## jQuery API

[.end()](https://api.jquery.com/end/)
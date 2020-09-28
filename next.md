Получить следующий элемент. Если предоставлен селектор, он извлекает следующий элемент только в том случае, если он соответствует этому селектору.

## Пример

Найти следующий элемент каждой не активной кнопки.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>next demo</title>
    </head>
    <body>
        <div><button disabled="disabled">First</button> - <span></span></div>
        <div><button>Second</button> - <span></span></div>
        <div><button disabled="disabled">Third</button> - <span></span></div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('button[disabled]')->next()->text('this button is disabled');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>next demo</title>
    </head>
    <body>
        <div><button disabled>First</button> - <span>this button is disabled</span></div>
        <div><button>Second</button> - <span></span></div>
        <div><button disabled>Third</button> - <span>this button is disabled</span></div>
    </body>
</html>
```

## jQuery API

[.next()](https://api.jquery.com/next/)
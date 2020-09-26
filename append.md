Вставить в конец каждого элемента в наборе элементов.

## Пример

Добавить HTML ко всем параграфам.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>append demo</title>
    </head>
    <body>
        <p>I would like to say: </p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->append('<strong>Hello</strong>');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>append demo</title>
    </head>
    <body>
        <p>I would like to say: <strong>Hello</strong></p>
    </body>
</html>
```

## jQuery API

[.append()](https://api.jquery.com/append/)
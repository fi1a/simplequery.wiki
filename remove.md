Удалить набор элементов из DOM.

## Примеры

### Пример 1

Удалить все параграфы.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>remove demo</title>
    </head>
    <body>
        <p>Hello</p>
        how are
        <p>you?</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->remove();
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>remove demo</title>
    </head>
    <body>
        
        how are
        
    </body>
</html>
```

### Пример 2

Удалить параграфы с текстом "Hello".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>remove demo</title>
    </head>
    <body>
        <p class="hello">Hello</p>
        how are
        <p>you?</p>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('p')->remove(':contains("Hello")');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>remove demo</title>
    </head>
    <body>
        
        how are
        <p>you?</p>
    </body>
</html>
```

## jQuery API

[.remove()](https://api.jquery.com/remove/)
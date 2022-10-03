Все предыдущие элементы до элемента, удовлетворяющего селектору.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prevUntil demo</title>
    </head>
    <body>
        <dl>
            <dt id="term-1">term 1</dt>
            <dd>definition 1-a</dd>
            <dd>definition 1-b</dd>
            <dd>definition 1-c</dd>
            <dd>definition 1-d</dd>
            <dt id="term-2">term 2</dt>
            <dd>definition 2-a</dd>
            <dd>definition 2-b</dd>
            <dd>definition 2-c</dd>
            <dt id="term-3">term 3</dt>
            <dd>definition 3-a</dd>
            <dd>definition 3-b</dd>
        </dl>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('#term-2')->prevUntil('dt')->css('background-color', 'red');
$sq('#term-3')->prevUntil($sq('term-1'))->css('color', 'green');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>prevUntil demo</title>
    </head>
    <body>
        <dl>
            <dt id="term-1" style="color: green;">term 1</dt>
            <dd style="background-color: red; color: green;">definition 1-a</dd>
            <dd style="background-color: red; color: green;">definition 1-b</dd>
            <dd style="background-color: red; color: green;">definition 1-c</dd>
            <dd style="background-color: red; color: green;">definition 1-d</dd>
            <dt id="term-2" style="color: green;">term 2</dt>
            <dd style="color: green;">definition 2-a</dd>
            <dd style="color: green;">definition 2-b</dd>
            <dd style="color: green;">definition 2-c</dd>
            <dt id="term-3">term 3</dt>
            <dd>definition 3-a</dd>
            <dd>definition 3-b</dd>
        </dl>
    </body>
</html>
```

## jQuery API

[.prevUntil()](https://api.jquery.com/prevUntil/)
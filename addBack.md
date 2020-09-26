Добавить предыдущий набор элементов в стек к текущему набору.

## Пример

Добавить к выбранным элементам find('p') предыдущий набор элементов $sq('div.after-addback').

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>addBack demo</title>
    </head>
    <body>
        <div class="left">
            <p><strong>Before <code>addBack()</code></strong></p>
            <div class="before-addback">
                <p>First Paragraph</p>
                <p>Second Paragraph</p>
            </div>
        </div>
        <div class="right">
            <p><strong>After <code>addBack()</code></strong></p>
            <div class="after-addback">
                <p>First Paragraph</p>
                <p>Second Paragraph</p>
            </div>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div.before-addback')
    ->find('p')
    ->addClass('background');

$sq('div.after-addback')
    ->find('p')
    ->addBack()
    ->addClass('background');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>addBack demo</title>
    </head>
    <body>
        <div class="left">
            <p><strong>Before <code>addBack()</code></strong></p>
            <div class="before-addback">
                <p class="background">First Paragraph</p>
                <p class="background">Second Paragraph</p>
            </div>
        </div>
        <div class="right">
            <p><strong>After <code>addBack()</code></strong></p>
            <div class="after-addback background">
                <p class="background">First Paragraph</p>
                <p class="background">Second Paragraph</p>
            </div>
        </div>
    </body>
</html>
```

## jQuery API

[.addBack()](https://api.jquery.com/addBack/)
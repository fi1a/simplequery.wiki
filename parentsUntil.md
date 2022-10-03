Возвращает все родительские элементы до элемента, удовлетворяющего селектору.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>parentsUntil demo</title>
    </head>
    <body>
        <ul class="level-1 yes">
            <li class="item-i">I</li>
            <li class="item-ii">II
                <ul class="level-2 yes">
                    <li class="item-a">A</li>
                    <li class="item-b">B
                        <ul class="level-3">
                            <li class="item-1">1</li>
                            <li class="item-2">2</li>
                            <li class="item-3">3</li>
                        </ul>
                    </li>
                    <li class="item-c">C</li>
                </ul>
            </li>
            <li class="item-iii">III</li>
        </ul>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('li.item-a')->parentsUntil('.level-1')->css('background-color', 'red');
$sq('li.item-2')->parentsUntil($sq('ul.level-1'))->css('border', '3px solid green');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>parentsUntil demo</title>
    </head>
    <body>
        <ul class="level-1 yes">
            <li class="item-i">I</li>
            <li class="item-ii" style="background-color: red; border: 3px solid green;">II
                <ul class="level-2 yes" style="background-color: red; border: 3px solid green;">
                    <li class="item-a">A</li>
                    <li class="item-b" style="border: 3px solid green;">B
                        <ul class="level-3" style="border: 3px solid green;">
                            <li class="item-1">1</li>
                            <li class="item-2">2</li>
                            <li class="item-3">3</li>
                        </ul>
                    </li>
                    <li class="item-c">C</li>
                </ul>
            </li>
            <li class="item-iii">III</li>
        </ul>
    </body>
</html>
```

## jQuery API

[.parentsUntil()](https://api.jquery.com/parentsUntil/)
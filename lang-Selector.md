Выбирает все элементы указанного языка.

## Пример

Задать классы элементам с определённым языком.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>empty demo</title>
    </head>
    <body>
        <h3>USA</h3>
        <div lang="en-us">red
            <div>white
                <div>and blue</div>
            </div>
        </div>
        <h3>España</h3>
        <div lang="es-es">rojo
            <div>amarillo
                <div>y rojo</div>
            </div>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div:lang(en-us)')->addClass('usa');
$sq('div:lang(es-es)')->addClass('spain');
```

Результат:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>empty demo</title>
    </head>
    <body>
        <h3>USA</h3>
        <div lang="en-us" class="usa">red
            <div>white
                <div>and blue</div>
            </div>
        </div>
        <h3>Espa&ntilde;a</h3>
        <div lang="es-es" class="spain">rojo
            <div>amarillo
                <div>y rojo</div>
            </div>
        </div>
    </body>
</html>
```

## jQuery API

[:lang Selector](https://api.jquery.com/lang-selector/)
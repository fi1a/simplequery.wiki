Есть ли элемент с таким ключем.

## Пример

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>has demo</title>
    </head>
    <body>
        <div class="content">
            <div class="news">
                <h1 class="title">News title</h1>
                <div class="body">
                    News body
                </div>
            </div>
        </div>
    </body>
</html>
```

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);

$sq('div')->has(0); // true
```
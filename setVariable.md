Устанавливает переменную.

## Пример

Установить переменные с ключами "news" и "title".

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>setVariable demo</title>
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
$sq->setVariable('news', 'body > .content > .news');
$sq->setVariable('title', 'h1');
$sq('{{news|unescape}} > {{title}}')->text(); // "News title"
```
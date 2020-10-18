Возвращает кодировку документа.

## Пример

Получить установленную кодировку документа.

```php
use Fi1a\SimpleQuery\SimpleQuery;

$sq = new SimpleQuery($html);
$sq->getEncoding(); // "UTF-8"

$sq = new SimpleQuery($html, 'Windows-1251');
$sq->getEncoding(); // "Windows-1251"
```
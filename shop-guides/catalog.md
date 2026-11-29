# Каталог и цены

## 1. Подключаем данные и раскладываем файлы

Открой папку, где лежит `artisan`. Уточни PHP и Laravel через `php -v` и `php artisan --version`. Зависимости и статические ресурсы проверь до начала практики. Скопируй локальные файлы Bootstrap в `public/css` и `public/js`. Изображения положи в `public/images` или используй принятое в проекте хранилище. В Blade подключай локальный CSS через `asset('css/bootstrap.min.css')`. Переменные подключения заполняй в `.env`, затем выполни `php artisan config:clear`.

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=shop_training
DB_USERNAME=local_user
DB_PASSWORD=
```

Вызови `DB::select('SELECT 1 AS ok')` через штатный инструмент проекта и сверь доступность таблицы `products`. Для готовой БД укажи в Eloquent реальный ключ и отключи `timestamps` для таблиц, в которых нет `created_at` и `updated_at`. В Blade используй `{{ $value }}` для данных из БД и `{{ asset(...) }}` для путей. При отсутствии картинки покажи заглушку из ресурсов.

## 2. Отдельно считаем цену и остаток

Сначала выпиши правило варианта. В образце с обувью скидка 25% действует для моделей без заказов за **предыдущий календарный месяц**. Если расчёт 15 июня, берём окно с 1 мая включительно до 1 июня невключительно. `30 дней назад` даёт другое окно. Для готового SQL ниже привяжи `?` к началу прошлого и текущего месяца в том же часовом поясе, что и даты в БД.

```sql
SELECT p.id, p.name, p.description, p.composition, p.image_path, p.price,
       c.name AS category, m.name AS manufacturer,
       COALESCE(stock.total, 0) AS total_stock,
       CASE WHEN sold.product_id IS NULL THEN ROUND(p.price * 0.75, 2)
            ELSE p.price END AS final_price
FROM products p
JOIN categories c ON c.id = p.category_id
JOIN manufacturers m ON m.id = p.manufacturer_id
LEFT JOIN (
  SELECT product_id, SUM(stock_qty) AS total
  FROM product_variants
  GROUP BY product_id
) stock ON stock.product_id = p.id
LEFT JOIN (
  SELECT DISTINCT v.product_id
  FROM orders o
  JOIN order_items i ON i.order_id = o.id
  JOIN product_variants v ON v.id = i.variant_id
  WHERE o.ordered_at >= ? AND o.ordered_at < ?
) sold ON sold.product_id = p.id
ORDER BY p.name, p.id;
```

Остаток суммируется отдельно от заказов. Если соединить обе таблицы напрямую, одна позиция может попасть в сумму несколько раз. При наличии статусов заказа уточни, какие учитываются при скидке. Ставки, ограничения и округление вынеси в одно правило, которое используют каталог, карточка и оформление.

```php
$today = now();
$periodEnd = $today->copy()->startOfMonth();
$periodStart = $periodEnd->copy()->subMonthNoOverflow();
$products = DB::select($catalogSql, [$periodStart, $periodEnd]);
```

## 3. Выводим карточки в Bootstrap

1. Заведи общий `layouts/app.blade.php` с логотипом, заголовком страницы и отступами. Опирайся на руководство по стилю из задания.
2. В списке используй `row g-3` и `col-12 col-md-6 col-lg-4`. В карточке выведи изображение, категорию, наименование, производителя, состав, цену и остаток. Проверь мобильную ширину.
3. Если выдан образец с обувью, подпиши остатки «много» при количестве выше 5 и «мало» при количестве до 5 включительно. Отдельно подсвети строки или карточки, где количество до 3 включительно. Нулевой остаток отмечай текстом и учитывай при оформлении.
4. Свяжи карточку с `GET /products/{product}`. Проверь товар без фото, с нулевым остатком, с несколькими размерами и с длинным описанием.

Сохрани короткий алгоритм: **прочитать каталог → суммировать остатки → найти продажи за период → рассчитать цену → отобразить → перейти к выбранному товару**. Если нужен отдельный файл алгоритма, сохрани блок-схему по требованиям варианта.

[Содержание](README.md) · [Дальше — фильтры и корзина](checkout.md)

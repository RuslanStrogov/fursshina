# Пресс-релиз: сайт «Фурсов — шины и диски» (Drupal 7 + Commerce) открыт публично

**Дата:** 31 декабря 2026 · **Репозиторий:** https://github.com/RuslanStrogov/fursshina

## Легаси-интернет-магазин 2016 года стал экспонатом

Исходники и база демо-каталога интернет-магазина **«Фурсов — Автомобильные шины и диски»** на **Drupal 7.53 с Drupal Commerce** восстановлены из архива и открыты публично. Проект поднят в Docker (MariaDB 10.4 + PHP 7.1 + nginx) и документирован.

## Что внутри

- **Каталог Commerce 1.x**: 2824 товара (`commerce_product`), цены, SKU-автогенерация (`commerce_autosku`), атрибуты/вариации, сравнение товаров, избранное (`commerce_wishlist`), рейтинги (`fivestar`, `rate`, `flag`);
- **Фильтры и поиск**: Facet API (`ajax_facets`, `facetapi_select`, `facetapi_pretty_paths`), Search API + БД-бэкенд, `search_api_ranges`/`search_api_sorts`;
- **Импорт прайсов**: Feeds + tamper + XLS + иерархия таксономии;
- **CMS-стек**: 84 контриб-модуля (Views, Panels, CTools, Rules, Media, CKEditor, Pathauto, Menu Block, MegaMenu), самописные `orenmode_config` и `md_slider`, тема **MegaDrupal MD Orenmode**;
- дамп `fs.sql` (~29.6 МБ, 364 таблицы), 192 файла картинок, Docker-развёртывание с `docker-compose.yml`, README с описанием функциональности и статуса.

## Почему это интересно

«Drupal 7 с Commerce — это то, на чём в 2016-м делали магазины в РФ, — говорит Руслан Строгов. — Здесь видно всё: `sites/all/modules/contrib` вместо Composer, Views 3 и Facet API вместо Elasticsearch, Feeds для прайсов, PHP-шаблоны темы. И одновременно видно, куда всё ушло: сегодня это Drupal 10 с Composer и Symfony Components, а PHP 7.1 и Drupal 7 — давно EOL. Хороший музейный экспонат и для тех, кому нужно разобрать унаследованный магазин».

## Честные оговорки

- В дампе — **демо-наполнение темы** (2824 товара — одежда), а не шины/диски; это следы установочного профиля Orenmode.
- Парольные хэши и `hash_salt` из дампа/конфига **удалены** перед публикацией; вход в админку — после сброса пароля.
- Тема MD Orenmode — коммерческий продукт MegaDrupal, её лицензия не GPL; публикация кода не передаёт прав на тему.
- Drupal 7.53 и PHP 7.1 — EOL; проект не рекомендуется для продакшна.

## Ссылки

- Репозиторий: https://github.com/RuslanStrogov/fursshina
- Хронология восстановления: `docs/REVIVAL-NOTES.md`

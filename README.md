# fursshina — «Фурсов: Автомобильные шины и диски» (Drupal 7 + Commerce)

<div align="center">

**Легаси-интернет-магазин на Drupal 7.53 с Commerce, восстановленный из резервного архива 2016 года.**

![Drupal](https://img.shields.io/badge/Drupal-7.53-0678BE?logo=drupal&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-7.1-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.4-003545?logo=mariadb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-GPL--2.0-blue)
![Status](https://img.shields.io/badge/status-%D1%8D%D0%BA%D1%81%D0%BF%D0%BE%D0%BD%D0%B0%D1%82-lightgrey)

</div>

---

## 🏛 Экспонат: какая была веб-разработка в 2016 году

Это **исторический экспонат** — замороженный слепок сайта и технологий 2016 года, а не действующий магазин.

- **Drupal 7** с **Drupal Commerce** — типовой стек интернет-магазина середины 2010-х: `hook_*`, `.info`-файлы, `tpl.php`, отсутствие Composer и PSR-4; модули клали в `sites/all/modules/contrib` вручную.
- Commerce 1.x: товары — это две сущности (`commerce_product` + node-«display»), цены через `field_data_commerce_price`, оформление заказа — модулями `commerce_*`.
- **Views** (1-е поколение Views 3) + **Facet API** для фильтров каталога, **search_api** + `search_api_db`, **Feeds** для импорта XML/XLS прайсов.
- Темы на **MegaDrupal (MD Orenmode)**: PHP-шаблоны, `template.php`, LESS/SASS-компиляция, jQuery 1.x, Bootstrap 3; саб-теминг делался через копирование и `hook_theme_registry_alter()`.
- **Taxonomy + Pathauto**, правила (`Rules`), `Panels`, `Heartbeat` — всё на glazed-функциях и `variable_*`.
- Обновление ядра — вручную через tar.gz; требовался `update.php`; «магических» CLI вроде Drush 8 (он уже был, но не как сейчас).
- Сборка/деплой — rsync/FTP, PHP 5.6–7.1, MySQL 5.5–5.7; ныне вся эта ветка Drupal и PHP — EOL.

> Сохранено как есть (с обезличиванием секретов), чтобы можно было увидеть, на чём строились корпоративные и e-commerce сайты 2016-го.

---

## 📑 Оглавление

- [Что это](#-что-это)
- [Функциональность](#-функциональность)
- [Структура репозитория](#-структура-репозитория)
- [База данных](#-база-данных)
- [Быстрый старт (Docker)](#-быстрый-старт-docker)
- [Состояние и известные проблемы](#-состояние-и-известные-проблемы)
- [Безопасность](#-безопасность)
- [Лицензия](#-лицензия)

---

## 🧾 Что это

**fursshina** — восстановленная из архива (`F:\Backup\Backup.zip` → `Documents/sites.zip` → `sites/fs`) копия сайта «Фурсов — Автомобильные шины и диски»: интернет-магазин на **Drupal 7.53** + **Drupal Commerce**. Код — корень репозитория (= docroot Drupal 7), база — дамп `fs.sql`, деплой — `deploy/` (Docker, локально `127.0.0.1:8092`).

> **Факт о содержимом:** в дампе — **демо-наполнение темы MegaDrupal Orenmode** (2824 товара — одежда: рубашки, футболки, джинсы), а не шины/диски. Это следы установочного профиля темы, сохранённые в бэкапе. Сам проект в заметках позиционируется как магазин шин и дисков; названия, тема и структура — «Фурсов/Оренмод».

---

## ⚙️ Функциональность

### Каталог и магазин (Drupal Commerce 1.x)

- **Товары:** сущность `commerce_product` (2824 записи) + node-тип `product` как display; цены — `field_data_commerce_price`; SKU-генерий `commerce_autosku`.
- **Категории:** `taxonomy_term_data` (33601 байт данных, ~десятки терминов, в т.ч. коллекции/категории темы); фильтры — **Facet API** (`ajax_facets`, `facetapi_bonus`, `facetapi_pretty_paths`, `facetapi_select`, `facetapi_taxonomy_sort`).
- **Поиск:** `search_api` + `search_api_db`, `commerce_search_api`, `search_api_ranges`, `search_api_sorts`, `search_api_taxonomy`.
- **Карточка товара:** `commerce_fancy_attributes` (атрибуты/вариации), `commerce_product_display_manager`, `commerce_product_comparison`, `commerce_wishlist` (избранное), `rate`/`fivestar`/`flag` (рейтинги и флаги).
- **Корзина/заказ:** `commerce_repair`, `commerce_feeds`, `commerce_autosku`, правила (`rules`), `job_scheduler`, `simplenews` (рассылка).
- **Импорт прайсов:** `feeds`, `feeds_tamper`, `feeds_xls`, `feeds_taxonomy_hierarchy`, `feeds_fetcher_directory`, `commerce_feeds` — массовый импорт XML/XLS.
- **Контент:** типы материалов `product` (2824), `portfolio` (10), `blog` (7), `partners` (5), `page` (1).

### CMS-обвязка Drupal 7

- 84 модуля в `sites/all/modules/contrib`: `views`, `panels`, `ctools`, `token`, `pathauto`, `rules`, `media` (+vimeo/youtube/soundcloud), `field_collection`, `entity`, `entityreference`, `inline_entity_form`, `skentity`, `libraries`, `jquery_update`, `ckeditor`, `menu_block`, `tb_megamenu`, `tb_megamenu`-стиль, `blockgroup`, `bean`, `l10n_update`, `taxonomy_manager`, `retina_images`, `lazyloader`, `image_url_formatter`, `oembed`-медиа.
- Свои модули (`sites/all/modules/custom/`): **`orenmode_config`** (настраиваемые блоки темы), **`md_slider`** (адаптивный слайдер с touch-свайпом, пакет MegaDrupal 7.x-2.19).
- Тема **`md_orenmode`** (MegaDrupal, 18 МБ: css/js/images/fonts/template.php/theme-settings.php; регионы header, menu, banner_left, banner_right, content, sidebar и др.; настройки пресетов, прелоадер, sticky-меню, social-links).
- Мультиязычность не включена; язык `und`.

### Витрина и меню

- Меню (`tb_megamenu`), баннеры/слайдер, портфолио и блог-разделы из демо-контента темы; `portfolio`-ноды «Paris Art Tranning» (демо).
- SEO: `pathauto`, `pathologic`, `transliteration`, `robotstxt`, `shortcode`.

---

## 📁 Структура репозитория

```
fursshina/                     # корень = docroot Drupal 7
├── includes/, modules/, profiles/, scripts/   # ядро Drupal 7.53
├── sites/
│   ├── all/
│   │   ├── modules/contrib/   84 контриб-модуля (commerce, views, panels, facets, feeds…)
│   │   ├── modules/custom/    orenmode_config, md_slider
│   │   └── themes/md_orenmode/  тема MegaDrupal «MD Orenmode» (18 МБ)
│   ├── default/
│   │   ├── settings.php       # БД db/fs, hash_salt обезличен, trusted hosts
│   │   └── files/             # 192 файла (9.1 МБ) — картинки товаров/темы
├── deploy/                    # Docker: mariadb:10.4 + php:7.1-fpm + nginx:alpine (127.0.0.1:8092)
│   ├── docker-compose.yml
│   ├── php/Dockerfile
│   └── nginx/default.conf
├── docs/REVIVAL-NOTES.md      # как поднято из архива, правки, локальные учётки
├── fs.sql                     # дамп БД (~29.6 МБ, 364 таблицы): каталог, тема, модули
├── index.php, cron.php, authorize.php, update.php? (—)
├── .htaccess, robots.txt, CHANGELOG.txt, LICENSE.txt
└── README.md
```

---

## 🗄️ База данных

Дамп **`fs.sql`** (~29.6 МБ, MySQL/MariaDB, utf8, 364 таблицы):

| Сущность | Количество |
|---|---|
| `commerce_product` | 2824 товара |
| `node` по типам | product 2824 · portfolio 10 · blog 7 · partners 5 · page 1 |
| пользователи | admin (uid 1, `info@fursshina.ru`), `svrauto`, `fursov` — служебные, клиентов нет |
| файлы `file_managed` | локальные картинки (192 файла в `files/`, ~9 МБ) |
| `commerce_order` | 1 тестовый заказ |
| таксономия | коллекции/категории темы (Fashion, Culture, Collection, Life Style, Beauty, …) |

⚠️ В целях публикации **парольные хэши пользователей в `fs.sql` заменены** на `$S$REDACTED_SALT_AND_HASH_REMOVED`, `hash_salt` и пароль БД в `settings.php` вынесены в переменные окружения (`FS_HASH_SALT`, `FS_DB_PASSWORD`) с плейсхолдерами. Из дампа не восстановится вход под `admin` — нужно сбросить пароль через `drush upwd` или SQL (Drupal 7: `UPDATE users SET pass = ...` с новым хэшем).

---

## 🚀 Быстрый старт (Docker)

```bash
git clone https://github.com/RuslanStrogov/fursshina.git
cd fursshina/deploy
docker compose up -d --build

# создать БД (имя fs) и пользователя
docker compose exec -T db mysql -uroot -previved -e \
 "CREATE DATABASE IF NOT EXISTS fs CHARACTER SET utf8 COLLATE utf8_general_ci;
  CREATE USER IF NOT EXISTS 'fs'@'%' IDENTIFIED BY 'fs';
  GRANT ALL ON fs.* TO 'fs'@'%'; FLUSH PRIVILEGES;"

# импорт дампа (из корня репозитория)
docker compose exec -T db mysql -uroot -previved fs < ../fs.sql
# открыть http://127.0.0.1:8092
```

**Примечания:**
- `settings.php` берёт пароль БД из `getenv('FS_DB_PASSWORD') ?: 'change-me'` — для локального запуска задайте env `FS_DB_PASSWORD=fs` (или впишите пароль `fs` в compose-окружение сервиса `php`); альтернатива — вписать пароль прямо в `settings.php` в своей копии.
- `hash_salt`: задать `FS_HASH_SALT` (произвольная строка) — иначе сгенерируется заново/изменится после обновления.
- В `settings.php` ранее были правки под Docker: `host` ⇒ `db`, порт 3306; в Dockerfile — Debian stretch через `archive.debian.org`.
- `sites/default/files/` содержит 192 файла (9.1 МБ) — изображения товаров/темы на месте.

---

## 🚦 Состояние и известные проблемы

| Аспект | Состояние |
|---|---|
| Код ядра Drupal 7.53 | ✅ Восстановлен из официального `drupal-7.53.tar.gz` (в архивной копии часть ядра/contrib была на junction-ссылках OpenServer) |
| База (fs.sql) | ✅ Есть демо-контент (2824 товара) — **но это демо одежды**, а не шин/дисков |
| Docker-деплой | ✅ Описан (`127.0.0.1:8092`), но в 2026 не перепроверялся после обезличивания секретов |
| Вход в админку | ⚠️ Хэши паролей в дампе обезличены — сбросить пароль |
| Сборка/стили | ⚠️ Тема MegaDrupal MD Orenmode — проприетарный платный шаблон (ThemeForest/MegaDrupal); лицензия на него не GPL |
| Обновления/безопасность | ❌ Drupal 7.53 (2017), PHP 7.1 — EOL; `devel` не в архиве; `update_free_access` по умолчанию FALSE |
| Тесты / CI | ❌ Нет |
| Мусор | ✅ `.idea/` удалены из публичной копии; история git переписана на один чистый коммит |
| Ссылки/контент | Демо-контент темы (портфолио «Paris Art Tranning», блог) — к магазину шин отношения не имеет |

---

## 🔒 Безопасность

- В публичной копии **удалены** `.idea/`, локальные парольные хэши, `hash_salt`, пароль БД; `.htpasswd` был вычищен из истории ещё до публикации.
- Бизнес-почты пользователей (`info@fursshina.ru`, `svrauto@fursshina.ru`, `fursov@fursshina.ru`) остаются в дампе — это служебные адреса компании, не клиенты.
- Контент каталога/картинки — из бэкапа/демо-профиля темы; перед публичным повторным использованием проверьте права.

---

## 📚 Документация

| Файл | Содержание |
|---|---|
| [`docs/REVIVAL-NOTES.md`](docs/REVIVAL-NOTES.md) | Как проект восстановлен из `F:\Backup\Backup.zip`, правки `settings.php`, ядро 7.53, локальные учётки |
| [`docs/PRESS-RELEASE.md`](docs/PRESS-RELEASE.md) | Пресс-релиз об открытии исходников |
| `README.txt` | Стандартный README Drupal 7 (не о проекте) |

---

## 📄 Лицензия

- Ядро Drupal и большая часть contrib-модулей — **GPL-2.0-or-later** (см. `LICENSE.txt`, `COPYRIGHT.txt`).
- Тема **md_orenmode (MegaDrupal)** и модули пакета MegaDrupal — коммерческие продукты; их лицензия не отображена в репозитории, публичное использование кода темы ограничено её лицензией.
- Дамп и картинки — демо-контент 2016 года, права не передаются.
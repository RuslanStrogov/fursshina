# fs (Фурсов — шины и диски) — восстановление из архива

**Что это:** сайт «Фурсов — Автомобильные шины и диски» (интернет-магазин, Drupal + Commerce).
**Стек:** Drupal 7.53 · PHP 7.1 · MySQL/MariaDB (utf8).
**Источник:** `F:\Backup\Backup.zip` → `Documents/sites.zip` → `sites/fs`.

## Как поднято
- Код: этот репозиторий (корень = docroot Drupal 7).
- БД: дамп `fs.sql` → база `fs`.
- Деплой: `deploy/`. Локально: `127.0.0.1:8092`.

## Правки при развёртывании
1. `sites/default/settings.php`: `$databases['default']['default']` — `host` ⇒ `db`, `port` `3306`.
2. Ядро Drupal 7.53 восстановлено из официального `drupal-7.53.tar.gz`
   (в архивной рабочей копии не хватало части файлов ядра/contrib — они были на junction-ссылках OpenServer;
    полную копию с модулями взяли из `Documents/sites.zip`).
3. Выключен режим обслуживания (`variable.maintenance_mode=0`).

## Учётные данные
- MySQL: root/`revived`; пользователь `fs` / `fs`, база `fs`.
- Drupal-админ: uid=1 `admin` / info@fursshina.ru.

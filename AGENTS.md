# AGENTS.md — правила работы с сайтом ch12ms.online

Сайт «12 микростартапов за 12 месяцев» (Hugo, деплой на GitHub Pages при push в `main`).
Канонический протокол управления ведётся в базе знаний Yar: `departments/product/integrations/ch12ms_site.md`. Этот файл — краткие правила для любой сессии, работающей в этом репозитории.

## Факты

- Рабочая директория контента: `content/` (`pages/` — статичные страницы, `posts/` — блог, `podpiska.md`, `oferta.md`, `privacy.md`)
- Конфиг: `hugo.toml` (меню, поиск, `publishDir = 'docs'`)
- Сборка: `C:\Hugo\hugo.exe` (v0.153.2 extended)
- Деплой: push в `main` → GitHub Actions (`deploy.yml`) → Pages, сайт обновляется за 1–2 минуты
- Анонсы: `telegram-notify.yml` автоматически постит новые не-черновиковые посты в Telegram

## Чек-лист публикации

1. Frontmatter: `title`, `date` (с `+03:00`), `description`, `draft`, `tags` (`categories` — по необходимости)
2. Картинки: для постов — `content/posts/image/` (путь в тексте `/posts/image/...`), общие — `static/images/` (`/images/...`)
3. Локальная проверка: `hugo server` (localhost:1313) либо сборка во временную папку `hugo --minify --destination <temp> --cleanDestinationDir` (не собирать поверх `docs/` без нужды)
4. `git add` только намеренных файлов, коммит с понятным сообщением, push в `main`
5. Верификация: статус Actions + проверка страницы на живом сайте
6. Telegram-анонс: проверить, что workflow отработал; не дублировать вручную

## Запреты

- НЕ редактировать `docs/` вручную (пересобирается автоматикой), не удалять `docs/`, `resources/`, `themes/hextra-main/`, `_index.md`
- Ничего не удалять без прямого распоряжения владельца (Аскера)
- Публикация, рассылки и любые внешние действия — только по явной команде владельца

## Известное состояние (09.12.2026)

- `main` = `origin/main`, последний коммит `eb33fd7` «Убрал Google Analytics», GA на live-версии отсутствует
- Локальная сборка и `git push --dry-run` проверены, работают

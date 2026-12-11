# AGENTS.md — правила работы с сайтом ch12ms.ai09t.tech

Сайт «12 микростартапов за 12 месяцев» (Hugo, деплой на GitHub Pages при push в `main`).
Основной домен: **https://ch12ms.ai09t.tech** (HTTPS enforced). Прежний `ch12ms.online` после переключения DNS отдаёт 301 через VPS.
Канонический протокол управления ведётся в базе знаний Yar: `departments/product/integrations/ch12ms_site.md`. Этот файл — краткие правила для любой сессии, работающей в этом репозитории.

## Факты

- Рабочая директория контента: `content/` (`pages/` — статичные страницы, `posts/` — блог, `podpiska.md`, `oferta.md`, `privacy.md`)
- Конфиг: `hugo.toml` (меню, поиск, `baseURL = 'https://ch12ms.ai09t.tech/'`, `publishDir = 'docs'`)
- Сборка: `C:\Hugo\hugo.exe` (v0.153.2 extended)
- **Хостинг — GitHub Pages, legacy-режим: сайт обслуживается из каталога `docs/` в репо.** После правок контента обязательно: `hugo --minify` → коммит → push (иначе изменения не попадут на сайт). `static/CNAME` и `docs/CNAME` = `ch12ms.ai09t.tech`, `.nojekyll` присутствует
- Деплой: push в `main` → `docs/` коммитится → Pages отдаёт за 1–2 минуты; workflow `deploy.yml` дополнительно собирает артефакт (не основной путь)
- Анонсы: `telegram-notify.yml` автоматически постит новые не-черновиковые посты в Telegram (BASE_URL — новый домен)
- Веб-UI GitHub (Settings → Pages) может сам коммитить Delete/Create CNAME — учитывать при pull/rebase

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

## Известное состояние (11.12.2026)

- Домен `ch12ms.ai09t.tech` работает: HTTPS enforced, сертификат LE выпущен, контент свежий
- Со стартовой убран раздел «Доска проектов-участников» (Miro) — коммит `7fe3175`
- `ch12ms.online` — ожидает переключения DNS на `46.17.99.180` (владелец применил, ждём распространение), затем LE-сертификат на VPS и HTTPS-301
- Строки про GA от 09.12: GA на live-версии отсутствует, сборка и push работают

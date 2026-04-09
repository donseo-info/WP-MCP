---
name: wp-categories-seo
description: |
  Generates and saves SEO titles and descriptions for all WordPress categories via Royal MCP API.
  Use this skill whenever the user wants to update, generate, refresh, or bulk-fill SEO data
  (title, description, meta) for WordPress categories, rubrics, tags, or taxonomy terms.
  Also triggers on: "обнови SEO категорий", "заполни мета для рубрик", "сгенерируй описания категорий",
  "update categories seo", "fill category meta", "bulk seo categories".
---

# WordPress Categories SEO — скилл

Этот скилл проходит по всем категориям WordPress, генерирует осмысленные SEO title и description
на основе названия категории и сохраняет их через REST endpoint темы Sagandali.

## Окружение

- WordPress сайт: `http://astra-wordpress.loc/wordpress`
- Royal MCP API ключ: `GTubh5HbgBtQW20gcuSwpMXy2mQ9PJCK`
- Заголовок для Royal MCP: `X-Royal-MCP-API-Key`
- Endpoint для сохранения term meta: `POST /wp-json/sagandali/v1/term-seo`
- Заголовок для term-seo endpoint: `X-Sagandali-Key` (тот же ключ)

## Инструменты

Используй MCP-инструмент `mcp__wordpress__wp_get_categories` для получения списка категорий.
Для сохранения — `curl` через Bash к `/wp-json/sagandali/v1/term-seo`.

## Алгоритм

### 1. Получить все категории

```
mcp__wordpress__wp_get_categories(per_page=100, hide_empty=false)
```

Из ответа для каждой категории берём: `id`, `name`, `slug`, `parent`.

### 2. Генерация SEO данных

Для каждой категории генерируй:

**seo_title** — развёрнутое название, ~60 символов:
- Раскрывает смысл категории полнее, чем исходное название
- Включает ключевые слова (ТУ, технические условия, стандарты — в зависимости от темы)
- Не заканчивается на "— Компания ТУ-Эксперт" (это для description)

Примеры:
- "Актуализация ТУ" → "Актуализация технических условий (ТУ) — порядок и требования"
- "ТУ для экспорта" → "Технические условия (ТУ) для продукции, поставляемой на экспорт"
- "ГОСТ 2.114-2016" → "ГОСТ 2.114-2016: требования к разработке технических условий"

**seo_description** — описание страницы, ~155 символов:
- Объясняет, что найдёт пользователь в этом разделе
- Заканчивается на "— Компания ТУ-Эксперт"

Пример:
- "Всё об обновлении и актуализации технических условий: когда необходима, как проводится, сроки и стоимость — Компания ТУ-Эксперт"

### 3. Сохранение

Для каждой категории отправь POST-запрос:

```bash
curl -s -X POST "http://astra-wordpress.loc/wordpress/wp-json/sagandali/v1/term-seo" \
  -H "X-Sagandali-Key: GTubh5HbgBtQW20gcuSwpMXy2mQ9PJCK" \
  -H "Content-Type: application/json" \
  -d '{"term_id": ID, "seo_title": "...", "seo_description": "..."}'
```

Для эффективности — сгенерируй все данные сразу, затем сохрани одним Python-скриптом (пакетно).

### 4. Отчёт

По завершению выведи таблицу: ID | Название | SEO Title | статус (OK/ERROR).
Укажи итог: сколько сохранено, сколько ошибок.

## Режимы запуска

**Полное обновление всех категорий** (по умолчанию):
> "обнови SEO всех категорий" / "запусти wp-categories-seo"

**Только пустые** (если пользователь хочет не перезаписывать существующие):
Перед сохранением можно проверить через `GET /wp-json/sagandali/v1/term-seo?term_id=ID`
и пропустить те, у которых уже есть данные. Уточни у пользователя если неясно.

**Конкретные категории**:
> "обнови SEO для категорий с ID 11, 13, 14"
Фильтруй список перед обработкой.

## Важно

- Используй `mcp__wordpress__wp_get_categories` — не curl для получения списка
- Генерируй SEO данные пакетно (все сразу в Python dict), не по одному
- Сохраняй через Bash/Python скрипт одним запуском — не дёргай curl 90 раз вручную
- Если категория — родительская (parent=0 и у неё есть дочерние), title должен отражать
  что это раздел-агрегатор, а не конкретная статья

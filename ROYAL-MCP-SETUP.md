# Подключение Royal MCP к Claude Code

Инструкция по подключению WordPress к Claude Code через плагин Royal MCP.  
Описаны все грабли, на которые мы наступили — чтобы не наступать повторно.

---

## 1. Установка плагина WordPress 9789789

1. Скачай плагин **Royal MCP** и установи в WordPress (Плагины → Добавить новый → Загрузить)
2. Активируй плагин
3. Перейди в **WP Admin → Royal MCP → Settings**
4. **Включи** переключатель "Enable Royal MCP Integration" ← **без этого ничего не работает**
5. Скопируй или сгенерируй **API Key** (например: `GTubh5HbgBtQW20gcuSwpMXy2mQ9PJCK`)
6. Сохрани настройки

Проверь что плагин работает:
```bash
curl -s "http://your-site.loc/wordpress/wp-json/royal-mcp/v1/site" \
  -H "X-Royal-MCP-API-Key: ВАШ_КЛЮЧ"
```
Должен вернуть JSON с информацией о сайте.

---

## 2. Создание .mcp.json

> **Важно:** файл должен лежать в той папке, из которой запускается Claude Code.
> Если Claude Code открыт в `/themes/sagandali/` — файл должен быть там же.

Создай файл `.mcp.json` в корне рабочей директории:

```json
{
  "mcpServers": {
    "wordpress": {
      "type": "http",
      "url": "http://your-site.loc/wordpress/wp-json/royal-mcp/v1/mcp",
      "headers": {
        "X-Royal-MCP-API-Key": "ВАШ_КЛЮЧ"
      }
    }
  }
}
```

### ⚠️ Частые ошибки

**Ошибка 1: `type: "sse"` вместо `"http"`**  
Royal MCP версии 1.4+ использует новый транспорт **Streamable HTTP** (спецификация 2025-03-26).  
SSE-эндпоинт возвращает: `{"error":"SSE transport deprecated","endpoint":".../mcp"}`  
→ Используй `"type": "http"` и URL `.../mcp`, не `.../sse`

**Ошибка 2: `.mcp.json` не в той папке**  
Claude Code ищет `.mcp.json` в текущей рабочей директории (той, что открыта в IDE/терминале).  
Если открыт `/themes/sagandali/`, а `.mcp.json` лежит в `/wordpress/` — не подхватится.  
→ Создай файл именно в корне открытой папки.

**Ошибка 3: плагин отключён**  
API возвращает `{"code":"plugin_disabled","message":"Royal MCP integration is disabled"}`  
→ WP Admin → Royal MCP → Settings → включи интеграцию.

**Ошибка 4: неправильный заголовок авторизации**  
Royal MCP ожидает: `X-Royal-MCP-API-Key`  
Не работают: `Authorization: Bearer ...`, `X-API-Key`, `X-RoyalMCP-Key`

---

## 3. Перезапуск Claude Code

После создания `.mcp.json` **обязательно полностью перезапусти** Claude Code:
- Закрой окно приложения
- Открой заново
- Подожди инициализации MCP (несколько секунд при старте)

После подключения в Claude появятся инструменты вида `mcp__wordpress__wp_get_posts` и т.д.

---

## 4. Доступные инструменты (36 шт.)

После подключения доступны следующие MCP-инструменты:

### Посты
- `wp_get_posts` — список постов
- `wp_get_post` — пост по ID
- `wp_create_post` — создать пост
- `wp_update_post` — обновить пост
- `wp_delete_post` — удалить пост
- `wp_count_posts` — количество постов по статусу

### Страницы
- `wp_get_pages` — список страниц
- `wp_get_page` — страница по ID
- `wp_create_page` — создать страницу
- `wp_update_page` — обновить страницу
- `wp_delete_page` — удалить страницу

### Категории и теги
- `wp_get_categories` — все рубрики
- `wp_get_tags` — все метки
- `wp_create_term` — создать рубрику/метку
- `wp_delete_term` — удалить рубрику/метку
- `wp_add_post_terms` — привязать рубрики/метки к посту
- `wp_count_terms` — количество терминов

### Медиа
- `wp_get_media` — список медиафайлов
- `wp_get_media_item` — медиафайл по ID
- `wp_delete_media` — удалить медиафайл
- `wp_count_media` — количество по типу

### Мета-поля постов
- `wp_get_post_meta` — получить мета-поля
- `wp_update_post_meta` — обновить мета-поле
- `wp_delete_post_meta` — удалить мета-поле

### Комментарии
- `wp_get_comments` — список комментариев
- `wp_create_comment` — создать комментарий
- `wp_delete_comment` — удалить комментарий

### Пользователи
- `wp_get_users` — список пользователей
- `wp_get_user` — пользователь по ID

### Сайт
- `wp_get_site_info` — информация о сайте
- `wp_search` — поиск по всему контенту
- `wp_get_option` — WordPress-опция из базы
- `wp_get_menus` — навигационные меню
- `wp_get_menu_items` — пункты меню
- `wp_get_plugins` — список плагинов
- `wp_get_themes` — список тем

---

## 5. Ограничения Royal MCP

Royal MCP **не умеет** сохранять term meta (SEO-поля для категорий).  
Для этого в теме Sagandali добавлен собственный REST endpoint:

```
POST /wp-json/sagandali/v1/term-seo
Header: X-Sagandali-Key: ВАШ_КЛЮЧ
Body: {"term_id": 85, "seo_title": "...", "seo_description": "..."}
```

Он реализован в `functions.php` (секция 12).

---

## 6. Текущие настройки проекта

| Параметр | Значение |
|----------|---------|
| Сайт | `http://astra-wordpress.loc/wordpress` |
| MCP endpoint | `/wp-json/royal-mcp/v1/mcp` |
| API Key | `GTubh5HbgBtQW20gcuSwpMXy2mQ9PJCK` |
| Заголовок | `X-Royal-MCP-API-Key` |
| Term SEO endpoint | `/wp-json/sagandali/v1/term-seo` |
| Заголовок term SEO | `X-Sagandali-Key` |
| Рабочая директория | `/wp-content/themes/sagandali/` |
| `.mcp.json` лежит | в корне темы (`sagandali/.mcp.json`) |

---

## 7. Диагностика проблем

**MCP не появляется после перезапуска:**
```bash
# Проверь что файл существует в нужном месте
ls /path/to/your/project/.mcp.json

# Проверь что сайт доступен
curl -s "http://your-site.loc/wordpress/wp-json/" | python3 -c "import json,sys; d=json.load(sys.stdin); print('OK:', d.get('name'))"

# Проверь Royal MCP endpoint
curl -s -X POST "http://your-site.loc/wordpress/wp-json/royal-mcp/v1/mcp" \
  -H "X-Royal-MCP-API-Key: ВАШ_КЛЮЧ" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
# Должен вернуть: {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-03-26",...}}
```

**Инструменты есть, но возвращают ошибки:**
- Проверь что XAMPP запущен (Apache + MySQL/SQLite)
- Проверь `/etc/hosts` — должна быть запись `127.0.0.1 your-site.loc`

<!-- mcp-name: io.github.atomno-mcp/mcp-rosreestr -->

# mcp-rosreestr

**Программный доступ к данным Росреестра не подтверждён.** Установка клиента позволяет запустить инструменты, но не гарантирует ответ источника. Для ручной сверки найдите объект по кадастровому номеру или адресу на [карте НСПД](https://nspd.gov.ru/).

Rosreestr cadastral MCP client. Automated data access is unconfirmed. Verify on the NSPD map.

[![PyPI version](https://img.shields.io/pypi/v/atomno-mcp-rosreestr.svg)](https://pypi.org/project/atomno-mcp-rosreestr/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MCP-compatible](https://img.shields.io/badge/MCP-compatible-blue.svg)](https://modelcontextprotocol.io/)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

Клиент обращается к Национальной системе пространственных данных (НСПД). Для поиска по кадастровому номеру предусмотрен и резервный запрос к Публичной кадастровой карте.

[Статус доступа в Атомно](https://atomno-mcp.ru/mcp/rosreestr/). Клиент предназначен для публичных характеристик объекта, без данных о собственниках.

## Инструменты клиента

Ниже описаны возможные результаты при успешном ответе источника. Состав полей зависит от объекта.

| Тул | Что делает |
|---|---|
| `lookup_by_cadastral` | По кадастровому номеру (например, `77:01:0001066:1234`) возвращает площадь, год постройки, кадастровую стоимость, ВРИ (вид разрешённого использования), адрес. |
| `lookup_by_address` | По свободному тексту адреса возвращает список найденных объектов с их КН (кадастровыми номерами) и confidence score. |
| `lookup_by_coords` | По геокоординатам (lat/lon в WGS84) возвращает объекты, которые НСПД нашла в указанной точке. |
| `get_cadastral_value` | Текущая кадастровая стоимость + локально кэшированная история переоценок. |

### Как читать результат поиска по адресу и координатам

- Успешный ответ с пустым `results` означает, что НСПД вернула выдачу без совпадений по запросу.
- `RosreestrCertificateError` означает, что клиент не смог проверить TLS-сертификат источника.
- `RosreestrAccessDeniedError` означает, что источник отказал в доступе (HTTP 401 или 403).
- `RosreestrParseError` означает, что ответ или карточки источника не удалось прочитать.

При ошибке доступа или разбора ответа результат поиска неизвестен.

## Локальный запуск клиента

```bash
# Через uvx (рекомендуется — без установки)
uvx atomno-mcp-rosreestr

# Или через pipx
pipx install atomno-mcp-rosreestr
mcp-rosreestr
```

### Подключение в Cursor

Добавьте в `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rosreestr": {
      "command": "uvx",
      "args": ["atomno-mcp-rosreestr"]
    }
  }
}
```

### Подключение в Claude Desktop

`%APPDATA%/Claude/claude_desktop_config.json` (Windows) или `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS):

```json
{
  "mcpServers": {
    "rosreestr": {
      "command": "uvx",
      "args": ["atomno-mcp-rosreestr"]
    }
  }
}
```

### CLI

```bash
atomno-mcp-rosreestr --help          # usage
atomno-mcp-rosreestr --version
atomno-mcp-rosreestr --check-config  # кэш + upstream NSPD/PKK
atomno-mcp-rosreestr --transport http --port 8000  # сетевой транспорт
```

### Health-check

```bash
atomno-mcp-rosreestr --check-config
```

Команда проверяет локальный кэш и HTTP-ответы главных страниц НСПД и ПКК. Даже при статусе `OK` успешное получение сведений об объекте не подтверждено.

## Конфигурация (env vars)

Canonical-имена — с префиксом `MCP_ROSREESTR_`. Legacy `ROSREESTR_*` поддерживаются с DeprecationWarning.

| Переменная | Описание | Default |
|---|---|---|
| `MCP_ROSREESTR_HTTP_TIMEOUT` | HTTP-таймаут для upstream-запросов (секунды) | `15.0` |
| `MCP_ROSREESTR_CACHE_PATH` | Путь к локальной SQLite-базе с кэшем | `./mcp_rosreestr_cache.sqlite` |
| `MCP_ROSREESTR_CACHE_TTL_LIVE` | TTL «живых» данных (стоимость) в секундах | `86400` (24 ч) |
| `MCP_ROSREESTR_CACHE_TTL_STATIC` | TTL «статичных» данных (площадь, год) в секундах | `604800` (7 дней) |
| `MCP_ROSREESTR_USER_AGENT` | Кастомный User-Agent для upstream | `atomno-mcp-rosreestr/<version> ...` |
| `MCP_ROSREESTR_LOG_LEVEL` | Уровень логирования (`DEBUG`…`CRITICAL`) | `INFO` |
| `MCP_ROSREESTR_API_KEY` | Четыре перечисленных инструмента не используют этот ключ | — |

## Источники данных

- **НСПД** (`nspd.gov.ru`) — основной источник, актуальный геопортал Росреестра.
- **ПКК** (`pkk5.rosreestr.ru`) — fallback (legacy), используется только если НСПД не отвечает или объект не найден.

Форматы обоих API могут меняться. Клиент сохраняет доступные поля карточки, а неподдерживаемый ответ поиска сообщает как ошибку источника.

## Кэширование и ratelimit

- Все ответы кэшируются локально в SQLite с раздельными TTL: 24 часа для волатильных (стоимость), 7 дней для статичных (адрес, площадь, год постройки).
- История кадастровых стоимостей накапливается локально из периодических обращений (open-данные не выдают полный аудит-trail).
- Запросы к upstream — politely-paced, без агрессивного fan-out.

## Тестирование

```bash
git clone https://github.com/atomno-mcp/mcp-rosreestr
cd mcp-rosreestr
pip install -e ".[dev]"
pytest -v
```

## Disclaimer / правовые ограничения

- **Не аффилирован** с Федеральной службой государственной регистрации, кадастра и картографии (Росреестр), НСПД (`nspd.gov.ru`) или Публичной кадастровой картой (ПКК). Независимый open-source клиент к публичным API.
- **Только открытые данные** — кадастровые номера, площадь, адрес, кадастровая стоимость. **Нет ПДн** (персональных данных) собственников, паспортов, телефонов.
- **Законное использование** — due-diligence, оценка недвижимости, аналитика на основе публичных реестров. Не для сбора ПДн, спама или обхода ограничений upstream.
- Данные носят **справочный характер**; для юридически значимых решений заказывайте официальную выписку ЕГРН (Единый государственный реестр недвижимости).
- Upstream API **недокументированы** и могут меняться без предупреждения. Используете на свой риск.

## Лицензия

[MIT](LICENSE) © Atomno

## Ссылки

- [GitHub](https://github.com/atomno-mcp/mcp-rosreestr)
- [PyPI](https://pypi.org/project/atomno-mcp-rosreestr/)
- [Issues / баг-трекер](https://github.com/atomno-mcp/mcp-rosreestr/issues)
- [MCP Catalog (Glama.ai)](https://glama.ai/mcp/servers/atomno-mcp/mcp-rosreestr)
- Семейство atomno MCP: [atomno-mcp.ru](https://atomno-mcp.ru)

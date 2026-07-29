# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Проект

**zai-limits** — standalone Python-CLI утилита для мониторинга квоты GLM Coding Plan (Z.AI). Только стандартная библиотека Python ≥3.12, без внешних зависимостей.

## Ключевые команды

### Разработка
```bash
# Запуск утилиты (после pip install .)
zai-limits                              # базовая квота
zai-limits --json                       # сырой JSON ответа
zai-limits --models                     # + расход по моделям  
zai-limits --platform zhipu             # платформа Zhipu (open.bigmodel.cn)
zai-limits --tz 8                       # часовой пояс для времени сброса

# Прямой запуск модуля (без установки)
python -m zai_limits                    # аналогично zai-limits

# Тесты
python -m pytest tests/                # все тесты
python -m pytest tests/test_zai_limits.py::RedirectSafetyTests  # конкретный класс
python -m pytest -v                    # verbose вывод
```

### Публикация на PyPI
```bash
# Сначала проверить на TestPyPI
scripts/release_pypi.sh testpypi

# Затем реальный релиз (требует поднятия версии в pyproject.toml)
scripts/release_pypi.sh pypi
scripts/release_pypi.sh all            # оба сразу
```

**Важно**: перед релизом поднять версию в `pyproject.toml` — PyPI не даёт перезалить существующую версию.

### Linting
```bash
python -m ruff check src/ tests/       # проверка кода  
python -m ruff format src/ tests/      # форматирование (опционально)
```

## Архитектура

### Структура
- `src/zai_limits/__init__.py` — основная логика (750+ строк), содержит весь функционал
- `src/zai_limits/__main__.py` — точка входа для `python -m zai_limits`
- `tests/test_zai_limits.py` — юнит-тесты (без сети, только моки)
- `scripts/release_pypi.sh` — автоматизация публикации на PyPI

### Основные компоненты

**Платформы**: `PLATFORMS` — словарь с endpoint'ами для Z.AI (api.z.ai) и Zhipu (open.bigmodel.cn). Ключи: `quota`, `models`, `tools`.

**Безопасность**:
- `_NoAuthRedirectHandler` — кастомный HTTPRedirectHandler, удаляющий `Authorization` перед редиректами (предотвращает утечку ключа при кросс-хост редиректах)
- `_SAFE_OPENER` — reuse-safe urllib opener с обработчиком безопасности

**Авторизация**: `resolve_api_key()` — platform-aware разрешение ключа:
1. Явный `--key sk-...`
2. `./.env` (или `--dotenv-path`) — `ZAI_API_KEY`/`ZHIPU_API_KEY`, читается функцией
   `_read_dotenv_key()` напрямую из файла (не через `os.environ`)
3. `~/.local/share/opencode/auth.json` → platform-specific provider entries
4. Системный env: `ZAI_API_KEY` (для zai) или `ZHIPU_API_KEY` (для zhipu) — last-resort fallback

`./.env` стоит выше `auth.json` и системного env специально: системная
`ZAI_API_KEY` может принадлежать другому инструменту (моонбридж/Codex-интеграция
и т.п.) и обновляться независимо от ключа zai-limits — `.env` даёт способ
закрепить актуальный ключ zai-limits, не трогая системную переменную.

**На будущее (не реализовано)**: поддержка нескольких ключей/аккаунтов Z.AI
(несколько именованных ключей + флаг выбора конкретного) — отложено по
явной просьбе пользователя, реализовать в следующем обновлении.

**Platform-aware credential isolation** (cycle-2/3 codex):
- Ключи выбираются СТРОГО по платформе через `PLATFORM_PROVIDERS`
- Generic OAuth-провайдеры (`openai`, `glm`) НЕ используются как Coding Plan ключи
- Env-резерв тоже platform-specific: `ZAI_API_KEY` только для zai, `ZHIPU_API_KEY` только для zhipu

**Запросы**: `fetch_json()` — GET с голым ключом в `Authorization` (без префикса `Bearer`). Возвращает `None` для пустых ответов.

**Форматирование**: функции `fmt_*()` и `progress_bar()` — человекочитаемый вывод лимитов, времени, countdown'ов.

**CLI**: `main()` — argparse-интерфейс, опции:
- `--key`, `--auth-path`, `--platform`
- `--tz` (часовой пояс, дробный OK)
- `--models`, `--json`

### Endpoint'ы (недокументированы Z.AI)

```
GET /api/monitor/usage/quota/limit     — лимиты / сброс / %
GET /api/monitor/usage/model-usage     — расход по моделям
GET /api/monitor/usage/tool-usage      — MCP-инструменты
```

Auth: голый API-ключ в `Authorization` (без `Bearer`). CN-аналог: `open.bigmodel.cn/api/monitor/usage/...`.

### Константы лимитов

`TOKENS_LIMIT_*` — расшифровка полей `limit.unit/number` (взято из opencode-glm-quota):
- `(3, 5)` → 5-часовое окно модельных токенов
- `(6, 1)` → недельный потолок модельных токенов

`limit_window_label()` — человекочитаемое окно по этим константам + `nextResetTime`.

## Происхождение

Контракт endpoint'ов и идея мониторинга взяты из community-плагина **opencode-glm-quota** (guyinwonder168, MIT). Этот пакет — независимый Python-порт под той же лицензией. Оригинальный endpoint-контракт: `src/api/endpoints.ts` в репозитории opencode-glm-quota.

## Тестирование

Тесты покрывают:
- **Redirect safety** — авторизация не утекает на кросс-хост редиректы
- **Platform isolation** — ключи выбираются строго по платформе, OAuth-токены не используются как API keys
- **Flag interaction** — `--models --json` включает и квоту, и модели

Тесты используют mock HTTP-серверы (`_Capture`, `_RedirectToOtherHost`) для проверки редирект-безопасности без реальных сетевых вызовов.

## Лимиты API Z.AI

При работе с Z.AI возможно получение ошибки 429 (превышение лимита частоты запросов согласно Fair Usage Policy). В таких случаях:
- Подождать некоторое время (лимиты обычно сбрасываются через определенный период)
- Использовать другую модель или endpoint
- Оптимизировать количество запросов
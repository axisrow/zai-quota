# Публикация на PyPI

## Разово: секреты

`.env` в корне репозитория (не коммитится, см. `.gitignore`):

```
TWINE_USERNAME=__token__
TEST_PYPI_TOKEN=pypi-...   # токен для test.pypi.org
PYPI_TOKEN=pypi-...        # токен для pypi.org
```

Токены — на pypi.org / test.pypi.org → Account settings → API tokens.

## Каждый релиз

1. Поднять версию в `pyproject.toml` (поле `version`) — PyPI не даёт перезалить
   существующую версию, даже если файлы изменились.
2. Запустить скрипт из корня репозитория:

   ```bash
   scripts/release_pypi.sh testpypi   # сначала проверить на TestPyPI
   scripts/release_pypi.sh pypi       # затем реальный релиз
   scripts/release_pypi.sh all        # оба сразу
   ```

Скрипт сам: подхватывает `.env`, чистит `dist/`/`build/`/`*.egg-info`,
собирает пакет (`python3 -m build --no-isolation`), проверяет артефакты
(`twine check`) и заливает через `twine upload`.

## Проверка после публикации

```bash
pip install --index-url https://test.pypi.org/simple/ --no-deps zai-limits==<версия>  # testpypi
pip install zai-limits==<версия>                                                       # pypi
zai-limits --help
```

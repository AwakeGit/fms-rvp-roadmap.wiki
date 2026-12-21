# Запуск и проверка

## Зависимости

Для backend нужны Python 3.13+ и uv. Для frontend нужны Node.js 20.19+ или 22.12+ и npm.

Проверить установленные версии:

```bash
python3.13 --version
uv --version
node --version
npm --version
```

## Получение кода

```bash
git clone https://github.com/AwakeGit/fms-rvp-roadmap.git
cd fms-rvp-roadmap
```

## Backend

В первом терминале из корня репозитория:

```bash
cd backend
uv sync
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

`uv sync` создаёт `.venv` и устанавливает версии из `uv.lock`. Флаг `--reload` перезапускает сервер после изменения Python-файлов.

Проверить API можно в браузере:

- `http://127.0.0.1:8000/docs` - интерактивная документация;
- `http://127.0.0.1:8000/api/questionnaire` - текущая анкета;
- `http://127.0.0.1:8000/api/roadmap` - дорожная карта для сохранённой анкеты.

## Frontend

Во втором терминале из корня репозитория:

```bash
cd frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 5173
```

Откройте `http://127.0.0.1:5173`.

`npm ci` устанавливает зависимости по `package-lock.json`. Frontend обращается к `http://127.0.0.1:8000`, поэтому backend должен быть запущен.

## Проверка изменений

Синтаксис backend:

```bash
cd backend
uv run python -m py_compile app/*.py
```

Сборка и проверка frontend:

```bash
cd frontend
npm run build
npm run lint
```

Каталог `dist` после сборки можно удалить. Для разработки он не нужен.

## Хранение данных

Анкета находится в оперативной памяти процесса uvicorn. Перезапуск backend возвращает приложение в пустое состояние. Дорожная карта не хранится: она создаётся заново при каждом запросе.

Если backend перезапускался, обновите страницу frontend и заполните анкету заново.

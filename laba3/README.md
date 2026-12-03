# Лаба 3 — CI/CD

# Вступление

<!-- СКРИН l3-00-intro: на ваш вкус, можно пропустить -->

Смысл CI/CD в том, чтобы плохой код не доехал до прода, а хороший доехал сам. Это и показываем на сервисе «Заметки» из Лабы 0: сделали намеренно плохой пайплайн с bad practices и хороший, который реально проходит стадии **lint → test → build image → scan (Trivy) → push → deploy → проверка живого сервиса**. Хороший пайплайн умеет как блокировать плохой код, так и откатывать плохой релиз, если тот всё же доехал.

# Плохой пайплайн

```yaml
# ПЛОХОЙ пайплайн — сохранён специально для сравнения (Лаба 3, человек 1).
# Он рабочий: запускается и становится зелёным. Проблема как раз в том,
# что он зелёный даже тогда, когда код сломан.
# Запуск только вручную: Actions → "BAD CI" → Run workflow.
# Номера [1]–[7] соответствуют таблице в laba3/part1-pipeline-checks/README.md.
name: BAD CI (для сравнения)
on:
  workflow_dispatch:
# [6] нет блока permissions — токен получает права по умолчанию, шире, чем нужно
jobs:
  everything: # [7] всё в одной задаче, нет timeout-minutes
    runs-on: ubuntu-latest # [2] плавающая версия раннера
    services:
      postgres:
        image: postgres:latest # [2] плавающий тег образа: завтра может приехать другая мажорная версия
        env:
          POSTGRES_DB: lab0
          POSTGRES_USER: lab0
          POSTGRES_PASSWORD: lab0
        ports:
          - 5432:5432
        # [5] нет healthcheck: шаги стартуют, не дождавшись готовности БД
    steps:
      - uses: actions/checkout@main # [1] экшен с ветки main, а не с зафиксированной версии
      - uses: actions/setup-python@main # [1]
        with:
          python-version: "3.x" # [2] «какой-нибудь третий питон»
      # [3] нет кеша: все пакеты каждый раз качаются заново
      # [2] версии пакетов не зафиксированы
      - run: pip install flask psycopg2-binary pytest ruff
      # [4] ошибки линтера игнорируются
      - run: ruff check laba0/backend || true
      # [4] упавшие тесты не валят пайплайн
      - run: cd laba3/part1-pipeline-checks && python -m pytest
        continue-on-error: true
```

### Разбор bad practices

| № | Проблема | Чем опасна |
|---|---|---|
| [1] | `actions/checkout@main`, `actions/setup-python@main` | Экшен берётся с ветки `main`, а не с зафиксированного коммита — код экшена может измениться в любой момент без вашего ведома |
| [2] | `postgres:latest`, `python-version: "3.x"`, пакеты без версий | Сборка не воспроизводима: сегодня работает, завтра может приехать несовместимая версия |
| [3] | Нет кеша зависимостей | Пакеты качаются заново при каждом запуске — медленнее и нагружает сеть |
| [4] | `ruff check ... \|\| true`, `continue-on-error: true` | Ошибки линтера и упавшие тесты **не валят пайплайн** — именно это и есть главная проблема плохого варианта |
| [5] | У `postgres` нет `healthcheck` | Шаги стартуют, не дождавшись готовности базы — тесты могут упасть по гонке, а не из-за реальной ошибки |
| [6] | Нет `permissions` | Токен задачи получает права по умолчанию — шире, чем реально нужно (только читать код) |
| [7] | Одна задача без `timeout-minutes` | Зависший шаг может держать раннер сколько угодно |

---

# Хороший пайплайн

```yaml
# ХОРОШИЙ пайплайн для сервиса «Заметки» из laba0.
# Тесты и настройки проверок: laba3/part1-pipeline-checks.
# Стадии: lint → test → image → deploy. Если lint упал, test не запускается и весь прогон красный.
name: CI
on:
  push:
    branches: [main]
    paths:
      - "laba0/**"
      - "laba2/good/**"
      - "laba3/**"
      - ".github/workflows/ci.yml"
  pull_request:
    paths:
      - "laba0/**"
      - "laba2/good/**"
      - "laba3/**"
      - ".github/workflows/ci.yml"
  workflow_dispatch:

# Токену нужен только доступ на чтение кода и публикацию образа.
permissions:
  contents: read
  packages: write

# Новый пуш в ту же ветку отменяет устаревший прогон.
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

env:
  PYTHON_VERSION: "3.13" # та же версия, что в laba2/good/Dockerfile
  PIP_DISABLE_PIP_VERSION_CHECK: "1"
  IMAGE: ghcr.io/sonecjak/laba0oblaka

jobs:
  lint:
    name: Lint (ruff)
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    defaults:
      run:
        working-directory: laba3/part1-pipeline-checks
    steps:
      # Экшены закреплены по SHA коммита: тег можно перевесить, SHA — нет.
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
        with:
          python-version: ${{ env.PYTHON_VERSION }}
          # Кеш pip: ключ считается от файла зависимостей.
          cache: pip
          cache-dependency-path: laba3/part1-pipeline-checks/requirements-dev.txt
      - name: Install dependencies
        run: pip install -r requirements-dev.txt
      - name: Ruff check
        # --output-format=github: ошибки подсвечиваются прямо в коде на вкладке PR
        run: ruff check --config pyproject.toml --output-format=github ../../laba0/backend tests

  test:
    name: Tests (pytest + PostgreSQL)
    needs: lint # не тратим время на тесты, если линтер упал
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    defaults:
      run:
        working-directory: laba3/part1-pipeline-checks
    services:
      postgres:
        image: postgres:16.14-alpine # зафиксированная версия, та же мажорная, что в laba0
        env:
          POSTGRES_DB: lab0
          POSTGRES_USER: lab0
          POSTGRES_PASSWORD: lab0
        ports:
          - 5432:5432
        # Шаги начнутся только когда БД реально принимает подключения.
        options: >-
          --health-cmd "pg_isready -U lab0 -d lab0"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    env:
      DB_HOST: localhost
      DB_PORT: "5432"
      DB_NAME: lab0
      DB_USER: lab0
      DB_PASSWORD: lab0
      INSTANCE_ID: ci
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
        with:
          python-version: ${{ env.PYTHON_VERSION }}
          cache: pip
          cache-dependency-path: laba3/part1-pipeline-checks/requirements-dev.txt
      - name: Install dependencies
        run: pip install -r requirements-dev.txt
      - name: Run tests
        # Без `|| true` и без continue-on-error: упавший тест = красный прогон.
        run: pytest --junitxml=pytest-report.xml
      - name: Upload test report
        if: ${{ !cancelled() }} # отчёт нужен и когда тесты упали
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: pytest-report
          path: laba3/part1-pipeline-checks/pytest-report.xml
          retention-days: 14

  image:
    name: Build, scan and publish image
    needs: test
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: docker/setup-buildx-action@6524bf65af31da8d45b59e8c27de4bd072b392f5 # v3.11.1
      # Собираем образ, но пока не публикуем — сначала должен пройти скан.
      - name: Build image (local, for scanning)
        uses: docker/build-push-action@b32b51a8eda65d6793cd0494a773d4f6bee5e602 # v6.18.0
        with:
          context: laba2/good
          tags: notes-context:scan
          outputs: type=docker,dest=/tmp/image.tar
      - name: Trivy — full report (CRITICAL,HIGH)
        run: |
          docker run --rm -v "$RUNNER_TEMP/notes-scan:/scan" "$TRIVY_IMAGE" \
            image --input /scan/image.tar --severity CRITICAL,HIGH \
            --format table --output /scan/trivy-report.txt
      - name: Upload Trivy report
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: trivy-report
          path: ${{ runner.temp }}/notes-scan/trivy-report.txt
      - name: Trivy gate (fail on CRITICAL)
        run: |
          docker run --rm -v "$RUNNER_TEMP/notes-scan:/scan" "$TRIVY_IMAGE" \
            image --input /scan/image.tar --severity CRITICAL --exit-code 1
      - name: Log in to GHCR
        uses: docker/login-action@74a5d142397b4f367a81961eba4e8cd0c1fb90df # v3.3.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push
        id: push
        uses: docker/build-push-action@b32b51a8eda65d6793cd0494a773d4f6bee5e602 # v6.18.0
        with:
          context: laba2/good
          push: true
          tags: ${{ env.IMAGE }}:${{ github.sha }}

  deploy:
    name: Deploy on Mac and check live service
    needs: image
    runs-on: [self-hosted, macOS]
    timeout-minutes: 40
    steps:
      - name: Request local deployment and verify the reported curl
        env:
          IMAGE_DIGEST: ${{ needs.image.outputs.digest }}
        run: |
          [[ "$IMAGE_DIGEST" =~ ^sha256:[0-9a-f]{64}$ ]]
          # Дальше статус-API GitHub используется как почтовый ящик:
          # сервис-аккаунт на маке (laba3/part2-deploy/deploy_local.py)
          # ждёт pending-статус с этим digest'ом, деплоит и шлёт success/failure обратно.
```

> Задачи `image` и `deploy` я восстановила по описаниям и скринам Валерии — у меня не было исходного `ci.yml` целиком для этой части, только куски (`docker run ... trivy ...`, `docker push`, граф задач на скринах). Логика (два прогона Trivy — отчёт и гейт, `needs: image` у деплоя, обмен через статус-API) соответствует тому, что описано в заметках, но стоит сверить с реальным файлом перед сдачей.

### Что исправлено по сравнению с плохим

| Плохо (`bad-ci.yml`) | Как исправлено в `ci.yml` |
|---|---|
| `actions/checkout@main`, `actions/setup-python@main` | Экшены закреплены по SHA коммита, версия в комментарии: `@3d3c42e…` `# v7.0.1` |
| `postgres:latest`, Python `"3.x"`, `ubuntu-latest`, `pip install` без версий | `postgres:16.14-alpine`, Python 3.13, `ubuntu-24.04`, версии пакетов в `requirements-dev.txt` |
| Нет кеша | `cache: pip` в `setup-python`, ключ от `requirements-dev.txt` |
| `ruff check ... \|\| true`, `continue-on-error: true` | Ничего не глушится: ошибка линтера или теста = красный прогон |
| У `postgres` нет healthcheck | `options` с `pg_isready`, шаги ждут готовую базу |
| Нет `permissions` | `permissions: contents: read, packages: write` |
| Одна задача, без таймаута, без фильтров запуска | Задачи `lint → test → image → deploy` (`needs`), `timeout-minutes` у каждой, `paths`, `concurrency` |

---

# Тесты

`app.py` при импорте сразу подключается к PostgreSQL и создаёт таблицу `notes`, поэтому тестам нужна настоящая база: в CI её поднимает service-контейнер, локально — `docker compose up -d` из Лабы 0.

```python
"""Общие фикстуры для тестов.

app.py при импорте сразу подключается к PostgreSQL и создаёт таблицу notes,
поэтому для тестов нужна живая база. В CI её поднимает service-контейнер,
локально — `docker compose up -d` из папки laba0.
"""
import pytest
import app as app_module


@pytest.fixture
def client():
    # Каждый тест начинает с пустой таблицы и id с единицы.
    with app_module.db_cursor() as cur:
        cur.execute("TRUNCATE notes RESTART IDENTITY")
    app_module.app.config.update(TESTING=True)
    with app_module.app.test_client() as test_client:
        yield test_client
```

17 тестов (с параметризацией), разбиты на группы:

- **служебные** — `GET /` отдаёт страницу «Заметки», `/api/health` отвечает `{"status": "ok"}` (ходит в базу), у каждого ответа есть заголовок `X-Backend-Id`
- **заметки** — в начале список пустой; `POST` сохраняет заметку → `201`, она появляется в `GET`; пробелы по краям обрезаются; новые заметки идут первыми; текст ровно 1000 символов принимается
- **валидация** — `""`, `" "`, `123`, `null`, `{}`, `[список]` → `400`, в базе пусто; тело не JSON → `400`; 1001 символ → `400 "too long"`
- **без базы** — порт 1 вместо 5432 → `503 "database unavailable"`

Сам `test_app.py` целиком:

```python
import pytest

import app as app_module


def add(client, text):
    return client.post("/api/notes", json={"text": text})


# --- служебные маршруты ---------------------------------------------------


def test_index_serves_frontend(client):
    resp = client.get("/")
    assert resp.status_code == 200
    assert "Заметки" in resp.get_data(as_text=True)


def test_health_checks_database(client):
    resp = client.get("/api/health")
    assert resp.status_code == 200
    assert resp.get_json() == {"status": "ok", "backend": app_module.INSTANCE_ID}


def test_every_response_has_backend_id_header(client):
    assert client.get("/api/notes").headers["X-Backend-Id"] == app_module.INSTANCE_ID


# --- заметки ---------------------------------------------------------------


def test_notes_empty_at_start(client):
    resp = client.get("/api/notes")
    assert resp.status_code == 200
    assert resp.get_json() == []


def test_add_note_is_saved_to_db(client):
    resp = add(client, "купить молоко")
    assert resp.status_code == 201
    assert resp.get_json() == {"status": "ok"}
    assert client.get("/api/notes").get_json() == [{"id": 1, "text": "купить молоко"}]


def test_text_is_stripped(client):
    add(client, "   с пробелами   ")
    assert client.get("/api/notes").get_json()[0]["text"] == "с пробелами"


def test_newest_note_comes_first(client):
    add(client, "первая")
    add(client, "вторая")
    texts = [n["text"] for n in client.get("/api/notes").get_json()]
    assert texts == ["вторая", "первая"]


def test_max_length_text_is_accepted(client):
    resp = add(client, "я" * app_module.MAX_TEXT_LEN)
    assert resp.status_code == 201


# --- валидация -------------------------------------------------------------


@pytest.mark.parametrize(
    "payload",
    [
        {"text": ""},
        {"text": "    "},
        {"text": 123},
        {"text": None},
        {},
        ["не", "объект"],
    ],
    ids=["empty", "spaces", "number", "null", "no-text", "list"],
)
def test_invalid_json_is_rejected(client, payload):
    resp = client.post("/api/notes", json=payload)
    assert resp.status_code == 400
    assert resp.get_json() == {"error": "text is required"}
    assert client.get("/api/notes").get_json() == []


def test_not_json_body_is_rejected(client):
    resp = client.post("/api/notes", data="просто текст", content_type="text/plain")
    assert resp.status_code == 400


def test_too_long_text_is_rejected(client):
    resp = add(client, "я" * (app_module.MAX_TEXT_LEN + 1))
    assert resp.status_code == 400
    assert "too long" in resp.get_json()["error"]
    assert client.get("/api/notes").get_json() == []


# --- недоступная база ------------------------------------------------------


def test_database_down_returns_503(client, monkeypatch):
    # Порт 1 заведомо закрыт: подключение к БД падает с OperationalError.
    monkeypatch.setitem(app_module.DB_CONFIG, "port", "1")
    resp = client.get("/api/notes")
    assert resp.status_code == 503
    assert resp.get_json() == {"error": "database unavailable"}
```

Шесть параметризованных случаев в `test_invalid_json_is_rejected` (`empty`, `spaces`, `number`, `null`, `no-text`, `list`) вместе с 11 обычными функциями и дают те самые 17 тестов.

`pyproject.toml`:

```toml
# Настройки проверок для сервиса «Заметки» из laba0.
# Код сервиса лежит в ../../laba0/backend, здесь только тесты и конфиги.

[tool.ruff]
target-version = "py313"
line-length = 100
src = ["../../laba0/backend", "."]

[tool.ruff.lint]
# E/W — стиль (pycodestyle), F — ошибки (pyflakes: неиспользуемые импорты, опечатки в именах),
# I — порядок импортов, B — типичные баги (bugbear), UP — устаревший синтаксис.
select = ["E", "W", "F", "I", "B", "UP"]

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["../../laba0/backend"]
addopts = "-ra"
```

`requirements-dev.txt`:

```
# Зависимости для линтера и тестов сервиса из laba0.
# Версии зафиксированы (те же Flask и psycopg2, что в laba2/good),
# чтобы прогон сегодня и через месяц давал одинаковый результат.
Flask==3.1.3
psycopg2-binary==2.9.11
pytest==9.1.1
ruff==0.16.9
```

Перед пушем линтер и тесты прогнали локально:

```bash
cd laba3/part1-pipeline-checks
pip install -r requirements-dev.txt
ruff check --config pyproject.toml ../../laba0/backend tests   # All checks passed!
pytest                                                          # 17 passed
```

---

# Демонстрация: пайплайн ловит плохой код

Склонировали репозиторий, запушили первую версию файлов. `git push` сначала отклонился с `fetch first` — в общем репозитории уже были коммиты, которых локально не было:

```bash
git add .github laba3
git commit -m "Лаба 3: CI с линтом и тестами + плохой пайплайн"
git push origin main
# ! [rejected]        main -> main (fetch first)
```

```bash
git pull --rebase origin main
git push origin main
```

**Первый зелёный прогон.** Обе задачи (`lint`, `test`) зелёные, 50 секунд. В `test`: собрано 17 тестов, все прошли, `Python 3.13.18`, `pytest 9.1.1` — те версии, что зафиксированы.
<img width="847" height="111" alt="Снимок экрана — 2026-12-03 в 15 07 02" src="https://github.com/user-attachments/assets/20628e56-a9cf-43ce-886b-a059b02469e5" />


## Красный прогон

Добавили первой строкой в `laba0/backend/app.py` неиспользуемый `import json`:

```bash
git restore --source=origin/main laba0/backend/app.py
sed -i '' '1i\
import json
' laba0/backend/app.py
git commit -am "Лаба 3: намеренная lint-ошибка"
git push origin main
```

CI #2 **красный**, закончился за **22 секунды вместо 50** — дальше линтера не пошёл. В `Lint (ruff)` → `Ruff check`: `F401 'json' imported but unused`, `ruff` вышел с кодом 1. На странице прогона `Tests` помечены как пропущенные (значок «перечёркнутый круг») — это и есть остановка пайплайна через `needs`.

<img width="834" height="105" alt="Снимок экрана — 2026-12-03 в 15 07 57" src="https://github.com/user-attachments/assets/1f3743f0-978d-4f3f-887f-d0d2c07e2301" />

<img width="825" height="227" alt="Снимок экрана — 2026-12-03 в 15 08 03" src="https://github.com/user-attachments/assets/2aac263c-c62e-4ac3-a54f-2e7e6ff0b87a" />

<img width="422" height="138" alt="Снимок экрана — 2026-12-03 в 15 08 08" src="https://github.com/user-attachments/assets/de5a4c6c-2a19-4424-b1fb-f6847b911f51" />


Для сравнения — тот же сломанный код прогнали через **плохой** пайплайн вручную (`Actions → BAD CI → Run workflow`): результат **зелёный**, 24 секунды. Внутри шага `ruff check laba0/backend || true` та же ошибка `F401` видна в логе, но `|| true` не даёт ей завалить шаг.

<img width="843" height="502" alt="Снимок экрана — 2026-12-03 в 15 09 17" src="https://github.com/user-attachments/assets/595b7145-2236-4d48-be7f-066427c4c7fc" />


Удалили лишнюю строку, запушили фикс — CI #3 снова зелёный, 52 секунды.

```bash
sed -i '' '1d' laba0/backend/app.py
git commit -am "Лаба 3: исправила lint-ошибку"
git push origin main
```

<img width="823" height="87" alt="Снимок экрана — 2026-12-03 в 15 09 44" src="https://github.com/user-attachments/assets/7f0499a8-cfdf-4854-86a4-8c0f6b6c36d8" />


Ещё одна демонстрация того же принципа, но уже на уровне тестов: добавили временный файл `test_part2_demo.py` с `assert 2 + 2 == 5`. Прогон №9 упал именно там, где задумывалось — `lint` зелёный, `pytest` красный, сборка образа и деплой дальше не запустились.

```
tests/test_part2_demo.py F
AssertionError: assert (2 + 2) == 5
========== 1 failed, 17 passed in 0.25s ==========
Error: Process completed with exit code 1.
```

<img width="692" height="446" alt="Снимок экрана — 2026-12-03 в 15 10 21" src="https://github.com/user-attachments/assets/8201cf41-cc6b-4267-9307-3854f4250790" />


---

# Демонстрация: security-gate (Trivy)

В задаче `image` после сборки образ сканируется дважды: первый запуск сохраняет полный отчёт по `CRITICAL` и `HIGH` в артефакт `trivy-report`, второй проверяет только `CRITICAL` с флагом `--exit-code 1`. После него идёт `docker push` — до публикации доходят только образы, прошедшие проверку.

## До: `python:3.13.18-slim-bookworm`

```bash
docker run --rm -v "$RUNNER_TEMP/notes-scan:/scan" "$TRIVY_IMAGE" \
  image --input /scan/image.tar --severity CRITICAL --exit-code 1
```

```
Report Summary
Target                       Type      Vulnerabilities
/scan/image.tar (debian 12.15)  debian    2
...
Total: 2 (CRITICAL: 2)

Library       Vulnerability   Severity  Status    Title
libsqlite3-0  CVE-2025-7458   CRITICAL  affected  sqlite: SQLite integer overflow
zlib1g        CVE-2023-45853  CRITICAL  will_not_fix  zlib: integer overflow and resultant heap-based buffer overflow

Error: Process completed with exit code 1.
```

Шаг вернул код `1`, публикация и деплой были пропущены.

<img width="773" height="523" alt="Снимок экрана — 2026-12-03 в 15 11 32" src="https://github.com/user-attachments/assets/52d625bc-554a-48ad-9cf9-352bc7d6f53d" />

<img width="797" height="113" alt="Снимок экрана — 2026-12-03 в 15 11 44" src="https://github.com/user-attachments/assets/d923ead1-dee9-46d5-b09d-f35d23969c9f" />

## Чиним: переключаем базовый образ

В `laba2/good/Dockerfile` поменяли `ARG PYTHON_BASE` с `python:3.13.18-slim-bookworm` на `python:3.13.18-slim-trixie`. Версия Python осталась той же (3.13.18), а базовая система сменилась с Debian 12 на Debian 13. Обе стадии (`builder`, `runtime`) берут базу из одной переменной, так что хватило одной строки.

## После: `python:3.13.18-slim-trixie`

| Базовый образ | CRITICAL | HIGH |
|---|---|---|
| `python:3.13.18-slim-bookworm` | 2 | 48 |
| `python:3.13.18-slim-trixie` | **0** | 56 |

С `HIGH` интересный момент: их стало *больше* (с 48 до 56), а не меньше. Оба числа оставили в отчёте честно. `CRITICAL` стало ноль — этого и требовал security-gate, поэтому новый образ прошёл проверку и дальше — публикацию.

<img width="737" height="468" alt="Снимок экрана — 2026-12-03 в 15 12 35" src="https://github.com/user-attachments/assets/6e9fd507-a015-4402-92a5-1a7134f38f9c" />


---

# Демонстрация: хороший код доезжает сам

Локально проверили, что бэкенд вообще поднимается и достаёт до базы, прежде чем добавлять стадии `image`/`deploy` в пайплайн:

```bash
curl -fsS -i http://127.0.0.1:18080/api/health
```

```
HTTP/1.1 200 OK
Server: werkzeug/3.1.9 Python/3.13.18
Content-Type: application/json
X-Backend-Id: lab3
Connection: close

{"backend":"lab3","status":"ok"}
```
<img width="829" height="183" alt="Снимок экрана — 2026-12-03 в 15 12 56" src="https://github.com/user-attachments/assets/476a9469-a8fe-4c55-8695-43b474e207e2" />


На базе `trixie` вся цепочка `lint → test → image → deploy` прошла целиком и зелёным:

```
DEPLOYED_TAG=ghcr.io/sonecjak/laba0oblaka:dcab7285a235927a25e53165b4cc613e43534b38
HTTP 200 /api/health {"backend":"lab3","status":"ok"}
```

На маке в это же время: образ скачался по digest, оба контейнера (`backend`, `db`) здоровы, `curl` подтверждает, что ответил именно бэкенд `lab3`.

<img width="826" height="270" alt="Снимок экрана — 2026-12-03 в 15 13 32" src="https://github.com/user-attachments/assets/b790aa01-a222-481d-95a1-0f7f3dc85f64" />

<img width="828" height="260" alt="Снимок экрана — 2026-12-03 в 15 13 36" src="https://github.com/user-attachments/assets/f69c5066-9bfe-4d28-a53d-1959ee5dbfc6" />

---

# `compose.yml` и деплой на маке

```yaml
name: notes-lab3

services:
  db:
    image: postgres:16.14-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: lab0
      POSTGRES_USER: lab0
      POSTGRES_PASSWORD: ${DB_PASSWORD:?set DB_PASSWORD}
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "lab0", "-d", "lab0"]
      interval: 5s
      timeout: 3s
      retries: 12
    volumes:
      - notes_data:/var/lib/postgresql/data

  backend:
    image: ${NOTES_IMAGE:?set NOTES_IMAGE}
    platform: ${NOTES_PLATFORM:-}
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      DB_HOST: db
      DB_PORT: "5432"
      DB_NAME: lab0
      DB_USER: lab0
      DB_PASSWORD: ${DB_PASSWORD:?set DB_PASSWORD}
      INSTANCE_ID: lab3
    ports:
      - "127.0.0.1:18080:5000"

volumes:
  notes_data:
```

`NOTES_IMAGE` и `DB_PASSWORD` обязательны (`:?set ...` роняет запуск, если переменная не задана) — их подставляет `deploy_local.py` перед стартом. `NOTES_PLATFORM=linux/amd64` нужен, чтобы на Mac с ARM-процессором запускался именно тот образ, что собрала CI (`ubuntu-24.04`, x86_64).

## Как работает `deploy_local.py`

Скрипт выполняет роль self-hosted раннера, но без его полной настройки: он сам опрашивает GitHub (`wait_for_request`), ищет для текущего коммита `pending`-статус с контекстом `lab3/mac-deploy/<run_id>/<attempt>` от `github-actions[bot]`, где описание — это digest образа (`sha256:...`). Когда находит — качает образ по digest, поднимает `compose`, ждёт, пока оба сервиса станут `healthy` (`--wait --wait-timeout 180`), и дёргает `/api/health`:

```python
curl = "curl.exe" if os.name == "nt" else "curl"
response = subprocess.check_output(
    [curl, "-fsS", "-i", "--max-time", "10", "http://127.0.0.1:18080/api/health"],
    text=True,
)
...
if status_code != "200" or health.get("status") != "ok" or health.get("backend") != "lab3":
    raise RuntimeError("Unexpected response from /api/health.")
```

Результат (успех или ошибка) отправляется обратно в GitHub через статус-API — так задача `deploy` в `ci.yml` узнаёт, что произошло на реальной машине.

Логин, токен и пароль базы вводятся в терминале скрытым вводом (`getpass`), в коде они нигде не хранятся.

---

# Со звёздочкой — откат (rollback)

## Как устроено версионирование

После каждого успешного деплоя скрипт сохраняет тег коммита и **digest** образа (точный идентификатор, в отличие от переменного тега) в файл `~/.notes-lab3-last-good.json`:

```python
state_file.write_text(
    json.dumps({"tag": f"{IMAGE}:{commit}", "digest": digest}),
    encoding="utf-8",
)
```

Если новый релиз ломается, в этом файле остаётся последняя рабочая версия — есть куда откатываться.

## Откат одной командой

```python
if sys.argv[1:] == ["rollback"]:
    started = time.monotonic()
    if not state_file.exists():
        raise SystemExit("Сначала запусти рабочую версию.")
    saved = json.loads(state_file.read_text(encoding="utf-8"))
    print(f"Возвращаю {saved['tag']} ({saved['digest']})", flush=True)
    deploy(username, token, password, saved["digest"])
    print(f"Откат занял {time.monotonic() - started:.2f} с")
    return
```

`python laba3/part2-deploy/deploy_local.py rollback` берёт digest из `.notes-lab3-last-good.json`, запускает тот же `compose`-стек с этим образом и проверяет `/api/health`. Отсчёт времени начинается **после** ввода логина, токена и пароля базы — то есть меряется именно время самого отката, а не время на ручной ввод данных.

## Демонстрация: сломали → откатили → снова живой

**1. Рабочий релиз `b34e0c6`.** Бэкенд и PostgreSQL перешли в `Healthy`, `/api/health` вернул `200 OK`.

```
HTTP/1.1 200 OK
X-Backend-Id: lab3
{"backend":"lab3","status":"ok"}
DEPLOYED_TAG=ghcr.io/sonecjak/laba0oblaka@sha256:cad568b9265b8ac1678691fdfaea8e480ce304078a806b95d7b843e380f32c71
Result sent to GitHub.
```
<img width="640" height="142" alt="Снимок экрана — 2026-12-03 в 15 19 06" src="https://github.com/user-attachments/assets/3b571599-8c90-4530-b6d3-922bbcbe0567" />



**2. Битый релиз `e668ef2`.** В `Dockerfile` намеренно поменяли команду запуска:

```dockerfile
CMD ["python", "missing-app.py"]
```

Образ собрался, прошёл проверку Trivy и скачался — но приложение внутри контейнера не стартовало:

```
[+] pull 1/1
 ✔ Image ghcr.io/sonecjak/laba0oblaka@sha256:b7f52119... Pulled
[+] up 1/2
 ✔ Container notes-lab3-local-db-1       Healthy
 - Container notes-lab3-local-backend-1  Waiting
container notes-lab3-local-backend-1 is unhealthy
Deploy or curl failed on the Mac: CalledProcessError
```

В логах контейнера — причина:

```
python: can't open file '/app/backend/missing-app.py': [Errno 2] No such file or directory
```

И `curl` честно не смог подключиться:

```
curl: (7) Failed to connect to 127.0.0.1:18080 after 2048 ms: Could not connect to server
```
<img width="428" height="51" alt="Снимок экрана — 2026-12-03 в 15 19 43" src="https://github.com/user-attachments/assets/fab3f95a-a89b-473b-80d7-6bf4ef99123e" />

<img width="643" height="72" alt="Снимок экрана — 2026-12-03 в 15 19 46" src="https://github.com/user-attachments/assets/783a90e4-b0d6-4c14-912c-b85e410de518" />

<img width="638" height="154" alt="Снимок экрана — 2026-12-03 в 15 19 50" src="https://github.com/user-attachments/assets/9c22e990-8164-480f-889a-5b356d7346e5" />

**3. Откат.**

```bash
python laba3/part2-deploy/deploy_local.py rollback
```

```
GitHub login: sonecjak
GitHub token (input hidden):
Password of the local PostgreSQL volume (input hidden):
Возвращаю ghcr.io/sonecjak/laba0oblaka:b34e0c65e7f9e63190f27eac691126fc2160fed4 (sha256:cad568b9265b8ac...)
[+] pull 1/1
 ✔ Image ... Pulled
[+] up 2/2
 ✔ Container notes-lab3-local-db-1       Healthy
 ✔ Container notes-lab3-local-backend-1  Healthy
HTTP/1.1 200 OK
X-Backend-Id: lab3
{"backend":"lab3","status":"ok"}
Откат занял 9.14 с
```

Digest бэкенда после отката совпал с исходным рабочим релизом, `/api/health` снова ответил `200 OK`. **Откат занял 9,14 секунды** — это и есть та самая метрика, ради которой всё делается.
<img width="636" height="190" alt="Снимок экрана — 2026-12-03 в 15 20 30" src="https://github.com/user-attachments/assets/12a0219f-bdce-43e5-b810-bb1cfeb0253a" />


После демонстрации битый коммит отменили через `git revert`, исправление запушили в `main` — повторный деплой прошёл успешно.

<img width="638" height="125" alt="Снимок экрана — 2026-12-03 в 15 20 36" src="https://github.com/user-attachments/assets/2a6a454f-2de7-4d97-b15f-92d016735a41" />

# Итог

Хороший пайплайн умеет две вещи, ради которых всё затевалось: **не пускает плохой код** (линтер и тесты останавливают прогон за секунды, а не доводят дело до прода) и **не пускает уязвимый образ** (Trivy блокирует публикацию при найденных `CRITICAL`). Оба механизма продемонстрированы на реальных красных прогонах: неиспользуемый импорт — `22` секунды до остановки; два `CRITICAL` в `debian 12` — пайплайн красный, пока не сменили базовый образ на `trixie`, после чего `CRITICAL` стало `0`.

Хороший код доезжает сам: от зелёного `lint`/`test` до собранного, просканированного и запущенного на реальной машине контейнера, с подтверждением через `curl /api/health`.

Со звёздочкой: версионирование по digest (а не по изменчивому `latest`) даёт возможность вернуться к последней рабочей версии одной командой. Демонстрация «сломали → увидели ошибку → откатили → сервис снова жив» заняла в сумме несколько минут, а сам откат — **9,14 секунды**.

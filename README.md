# Лаба 2 — Docker

# Вступление

Задача этой лабы: упаковать сервис «Заметки» из Лабы 0 в Docker-образ и поднять весь стек (база + бэкенд + фронт) одной командой через `docker compose`. По пути нужно было сделать два образа — намеренно «плохой» с bad practices и «хороший», где всё исправлено, — и доказать разницу цифрами: размером, пользователем, от которого всё запускается, и временем пересборки.

# Плохой Dockerfile

```dockerfile
# ПЛОХОЙ Dockerfile: ошибки сделаны специально, для сравнения с хорошим (лаба 2)

# [BAD 1] Нет тега, берётся python:latest. Полный образ где-то 1 ГБ, и завтра под latest может оказаться другая версия Python.
FROM python

WORKDIR /app

# [BAD 2] Нет .dockerignore, COPY . . тащит в образ всё подряд, включая venv.
# [BAD 3] Код копируется ДО установки библиотек -> любая правка app.py ломает кеш, и pip install выполняется заново.
COPY . .

RUN pip install -r requirements.txt

# [BAD 4] Нет USER, приложение работает от root.
CMD ["python", "app.py"]
```

### Разбор bad practices

1. **`FROM python` без тега.** Тянется `python:latest` — полный образ весом около 1 ГБ, и завтра под `latest` может оказаться другая версия Python. Сборка не воспроизводима.
2. **Нет `.dockerignore`.** `COPY . .` тащит в образ всё подряд, включая виртуальное окружение и прочий мусор из папки проекта.
3. **Код копируется до установки зависимостей.** `COPY . .` стоит перед `pip install`, поэтому любая правка `app.py` сбрасывает кеш, и библиотеки переустанавливаются заново при каждой пересборке.
4. **Нет `USER`.** Приложение работает от `root`.

Плюс нет `HEALTHCHECK` и нет multi-stage build — всё в одной стадии, со всеми инструментами сборки внутри финального образа.

---

# Хороший Dockerfile

```dockerfile
# Лаба 2: хороший образ приложения "Заметки"
# Этап 1. Устанавливаем зависимости в отдельное виртуальное окружение.
# Версия Python и дистрибутив указаны явно, без latest.
# Базовый образ для обеих стадий. В CI его можно переопределить для сравнения результатов Trivy.
ARG PYTHON_BASE=python:3.13.18-slim-trixie

FROM ${PYTHON_BASE} AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Сначала зависимости: правки app.py не сбрасывают кеш pip install.
COPY requirements.txt ./
RUN pip install -r requirements.txt

# Этап 2. Маленький образ для запуска — без файлов сборки.
FROM ${PYTHON_BASE} AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

# Приложение не должно работать от root.
RUN groupadd --system appgroup \
    && useradd --system --gid appgroup --home-dir /app --shell /usr/sbin/nologin appuser

# Путь выбран с учётом static_folder="../frontend" в app.py.
WORKDIR /app/backend
COPY --from=builder /opt/venv /opt/venv
COPY --chown=appuser:appgroup app.py ./
COPY --chown=appuser:appgroup frontend/index.html /app/frontend/index.html

USER appuser
EXPOSE 5000

# Проверяем именно /api/health (этот маршрут также обращается к PostgreSQL).
# В slim-образе нет curl, поэтому используем стандартную библиотеку Python.
HEALTHCHECK --interval=30s --timeout=5s --start-period=75s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/api/health', timeout=3).close()"

CMD ["python", "app.py"]
```

`.dockerignore` (создавался через `touch .dockerignore`, подробнее — в «Граблях»):

```
venv/
.venv/
__pycache__/
*.pyc
*.pyo
.pytest_cache/
.env
.env.*
.git/
.gitignore
.idea/
.vscode/
*.log
README*
Dockerfile*
.dockerignore
```

Кроме привычного мусора в списке есть `README*`, `Dockerfile*`, `.dockerignore` — сам Dockerfile и документация тоже не нужны внутри образа, который он же собирает.

### Что здесь исправлено

| Было в плохом | Стало в хорошем |
|---|---|
| `FROM python` (тянется `latest`) | `ARG PYTHON_BASE=python:3.13.18-slim-trixie` — зафиксированная версия и slim-дистрибутив, переопределяется через `ARG` при сборке |
| `COPY . .` до `pip install` | Сначала `COPY requirements.txt` → `pip install`, и только в `runtime` копируется `app.py` |
| Нет `.dockerignore` | Есть, исключает `venv`, `.git`, `.env`, кеши |
| Нет `USER`, запуск от root | Отдельные `appgroup`/`appuser` без домашней оболочки, `USER appuser` |
| Нет `HEALTHCHECK` | Есть, через `urllib` — в slim-образе нет `curl` |
| Одна стадия сборки | Multi-stage: `builder` ставит зависимости в `/opt/venv`, `runtime` копирует только готовый `venv` и код |

Путь `WORKDIR /app/backend` выбран с учётом того, как `app.py` ищет фронтенд: `Flask(__name__, static_folder="../frontend", ...)` — `frontend/index.html` должен лежать на уровень выше.

---

# Проверки хорошего образа

## 1. Размер

```bash
docker build --progress=plain -t notes-good .
docker images notes-good
```

```
IMAGE               ID             DISK USAGE   CONTENT SIZE
notes-good:latest   71b541e421e4   249MB        54MB
```

Для сравнения, плохой образ:

```
IMAGE              DISK USAGE   CONTENT SIZE
notes-bad:latest   1.69GB       438MB
```

Хороший образ **в 6,8 раза меньше на диске** и почти в 8 раз меньше в сжатом виде.
<img width="830" height="121" alt="Снимок экрана — 2026-12-02 в 10 58 05" src="https://github.com/user-attachments/assets/9adab56e-3ef5-4960-8a82-d2d51aa1327e" />


## 2. Пользователь

```bash
docker run --rm --entrypoint whoami notes-good
```

```
appuser
```

```bash
docker run --rm --entrypoint ls notes-good -la /app/backend
```

```
total 12
drwxr-xr-x 1 root     root     4096 Oct 27 07:47 .
drwxr-xr-x 1 root     root     4096 Oct 27 07:47 ..
-rw-r--r-- 1 appuser  appgroup 4001 Oct 22 05:40 app.py
```

Только `app.py` — ни `venv`, ни `.env`, ни самого `Dockerfile`. Папка может принадлежать `root` — важно, что процесс внутри неё запускается от `appuser`.

<img width="836" height="79" alt="Снимок экрана — 2026-12-02 в 11 00 27" src="https://github.com/user-attachments/assets/b954d755-e179-488e-be32-e82b011fc18a" />

<img width="830" height="160" alt="Снимок экрана — 2026-12-02 в 11 00 33" src="https://github.com/user-attachments/assets/c421f715-dc19-4a7b-b126-9fdf5f2e8bb6" />

## 3. Кеш и пересборка

Собрали образ без изменений:

```bash
time docker build --progress=plain -t notes-good .
```

```
#13 [builder 5/5] RUN pip install -r requirements.txt
#13 CACHED
docker build --progress=plain -t notes-good .  1,589 total
```

Добавили в `app.py` одну строку-комментарий `# cache-test` и повторили:

```bash
time docker build --progress=plain -t notes-good .
```

```
#12 [runtime 4/6] COPY --from=builder /opt/venv /opt/venv
#12 CACHED
#13 [runtime 5/6] COPY --chown=appuser:appgroup app.py ./
#13 DONE 0.0s
docker build --progress=plain -t notes-good .  2,609 total
```

Слой `COPY app.py` выполнился заново, `pip install` остался `CACHED` — пересборка заняла **2,609 секунды**.

Такая же правка в плохом Dockerfile (где `COPY . .` стоит перед `pip install`) пересобирает всё с нуля, включая установку библиотек, и заняла **11,9 секунды**.

> Компьютеры разные, поэтому дело не в самих секундах — а в том, что `pip install` в хорошем образе не запускается повторно.
<img width="785" height="53" alt="Снимок экрана — 2026-12-02 в 11 01 46" src="https://github.com/user-attachments/assets/35be43ae-c417-4565-9f87-7d82183f47fd" />

<img width="794" height="68" alt="Снимок экрана — 2026-12-02 в 11 01 40" src="https://github.com/user-attachments/assets/6b329ac8-33da-4157-8e31-bed0786a07e3" />

После эксперимента тестовый комментарий убрали.

## 4. HEALTHCHECK

```bash
docker inspect --format '{{.State.Health.Status}}' notes-good
```

```
healthy
```
<img width="836" height="71" alt="Снимок экрана — 2026-12-02 в 11 03 39" src="https://github.com/user-attachments/assets/8e375e92-3f4e-4fe6-9b90-64247d2fc4af" />


---

# Docker Compose

```yaml
# лаба 2, часть 3: весь стек «Заметки» поднимается одной командой
# запускать из папки laba2/compose:  docker compose up -d --build

name: laba2   # имя проекта, отсюда названия laba2-db-1, laba2_notes_db_data и т.д.

services:
  # база данных. порт наружу не открываем, к ней ходит только бэкенд
  db:
    cpus: "1.00"
    mem_limit: 256m
    memswap_limit: 256m
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_DB: lab0
      POSTGRES_USER: lab0
      POSTGRES_PASSWORD: lab0
    volumes:
      - notes_db_data:/var/lib/postgresql/data   # данные лежат в томе, поэтому не пропадают после docker rm
    networks:
      - backnet
    # [звёздочка] база готова, когда начинает принимать подключения
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U lab0 -d lab0"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  # бэкенд собирается из хорошего Dockerfile из laba2/good
  backend:
    cpus: "0.50"
    mem_limit: 128m
    memswap_limit: 128m
    build: ../good
    image: notes-good
    restart: unless-stopped
    environment:
      DB_HOST: db              # к базе обращаемся просто по имени сервиса
      DB_PORT: "5432"
      DB_NAME: lab0
      DB_USER: lab0
      DB_PASSWORD: lab0
      INSTANCE_ID: backend
    networks:
      - frontnet               # отсюда к нему ходит nginx
      - backnet                # а отсюда он сам ходит в базу
    # [звёздочка] бэкенд не стартует, пока база не готова
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/api/health', timeout=3).close()"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 20s

  # фронт: nginx отдаёт страничку, а запросы на /api передаёт бэкенду
  frontend:
    cpus: "0.25"
    mem_limit: 64m
    memswap_limit: 64m
    image: nginx:1.27-alpine
    restart: unless-stopped
    ports:
      - "8080:80"              # наружу открыт только этот порт
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ../good/frontend:/usr/share/nginx/html:ro
    networks:
      - frontnet               # в backnet его не добавляем, так что до базы он не дотянется
    depends_on:
      backend:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1/"]
      interval: 10s
      timeout: 3s
      retries: 3

networks:
  frontnet: {}                 # сеть nginx и бэкенда
  backnet:                     # сеть бэкенда и базы
    internal: true             # из этой сети нет выхода в интернет

volumes:
  notes_db_data: {}
```

```nginx
server {
    listen 80;
    server_name _;

    # у докера внутри есть свой DNS, через него nginx узнаёт, где живёт backend
    # valid=10s: если бэкенд перезапустится с другим IP, nginx через 10 сек это заметит
    resolver 127.0.0.11 valid=10s;

    # отсюда отдаём саму страничку с заметками (папка laba2/good/frontend)
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # всё, что начинается с /api/, отправляем бэкенду
    location /api/ {
        set $backend_upstream http://backend:5000;
        proxy_pass $backend_upstream;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_connect_timeout 3s;
        proxy_read_timeout 10s;
    }
}
```

### Что тут происходит

**Три сервиса.** `db` — обычный PostgreSQL как в Лабе 0, `backend` собирается из хорошего `Dockerfile` (`build: ../good`), `frontend` — nginx. Имя проекта задано явно (`name: laba2`), отсюда имена контейнеров вида `laba2-db-1`.

**Имена вместо адресов.** Сервисы находят друг друга по именам — Docker сам поднимает DNS. Бэкенду не нужен IP базы, достаточно `DB_HOST: db`. В nginx — `proxy_pass http://backend:5000`.

Обратите внимание на `resolver 127.0.0.11 valid=10s;` — это встроенный DNS Docker. Без него nginx резолвил бы имя `backend` только один раз при старте и не заметил бы, если контейнер пересоздастся с другим IP.

**Две сети.** В `frontnet` живут `frontend` и `backend`, в `backnet` — `backend` и `db`. Бэкенд — единственный, кто сидит в обеих. У фронта с базой нет ни одной общей сети. `internal: true` у `backnet` значит, что из неё нет выхода в интернет.

**Именованный том.** `notes_db_data:/var/lib/postgresql/data` — файлы базы хранятся в отдельном томе Docker, а не внутри контейнера. Удаление контейнера их не трогает.

**Порт пробрасывается только у фронта.** `8080:80` есть только у `frontend`. У `backend` и `db` портов наружу нет вообще.

**`healthcheck` + `depends_on: condition: service_healthy`.** У базы проверка через `pg_isready` — база здорова, когда реально принимает подключения. Бэкенд не стартует, пока база не станет `healthy`, фронт — пока не станет `healthy` бэкенд.

**`restart: unless-stopped`.** Упавший процесс внутри контейнера Docker поднимает заново сам; не поднимает только после ручного `docker stop`.

**Лимиты CPU и памяти у всех трёх сервисов.** Это уже итоговые значения из раздела «Со звёздочкой, часть 2».

---

# Как запустить

```bash
cd laba2/compose
docker compose up -d --build
```

```
[+] Building 17.4s (18/18) FINISHED
 ✔ Image nginx:1.27-alpine       Pulled
 ✔ Image notes-good              Built
 ✔ Network laba2_frontnet        Created
 ✔ Network laba2_backnet         Created
 ✔ Volume laba2_notes_db_data    Created
 ✔ Container laba2-db-1          Healthy
 ✔ Container laba2-backend-1     Healthy
 ✔ Container laba2-frontend-1    Started
```

Порядок старта важен: сначала `db` становится `Healthy`, потом `backend`, и только потом стартует `frontend` — это `depends_on` с условием `service_healthy`.
<img width="858" height="580" alt="Снимок экрана — 2026-12-02 в 11 08 47" src="https://github.com/user-attachments/assets/593f9a0a-7f48-46e4-adff-d1ec8f15f9ae" />


```bash
docker compose ps
```

```
NAME                IMAGE        SERVICE    STATUS                   PORTS
laba2-backend-1     notes-good   backend    Up (healthy)             5000/tcp
laba2-db-1          postgres:16  db         Up (healthy)             5432/tcp
laba2-frontend-1    nginx:1.27-alpine  frontend  Up (healthy)       0.0.0.0:8080->80/tcp
```

Наружу открыт только `8080` у фронта. У `backend` и `db` порты просто существуют внутри, но не проброшены на хост.

<img width="861" height="74" alt="Снимок экрана — 2026-12-02 в 11 10 48" src="https://github.com/user-attachments/assets/9d2c8ff4-538f-4c02-a69d-d89f42164aa9" />


Открываем `http://localhost:8080`, пишем заметку, жмём «Добавить» — она появляется в списке с подписью «Ответил бэкенд: backend».

<img width="490" height="651" alt="Снимок экрана — 2026-12-02 в 11 11 20" src="https://github.com/user-attachments/assets/7fc81d81-af1e-4ad7-a360-63db173a611c" />


---

# Проверки compose-стека

## 1. Данные переживают `docker rm`

Добавляем вторую запись через `curl`:

```bash
curl -X POST http://localhost:8080/api/notes \
  -H "Content-Type: application/json" \
  -d '{"text":"проверка тома"}'
```

```
{"status":"ok"}
```

Смотрим, что в базе (кириллица кодируется escape-последовательностями, поэтому через `json.tool`):

```bash
curl -s http://localhost:8080/api/notes | python3 -m json.tool --no-ensure-ascii
```

```json
[
  { "id": 2, "text": "проверка тома" },
  { "id": 1, "text": "первая заметка с сайта" }
]
```

Удаляем контейнер базы:

```bash
docker compose rm -s -f db
```

`-s` сначала останавливает контейнер, `-f` удаляет без вопросов. `laba2-db-1` пропадает из `docker compose ps -a` полностью. Но в `docker volume ls` том `laba2_notes_db_data` остаётся на месте.

Поднимаем заново:

```bash
docker compose up -d
```

Compose создаёт новый контейнер `db` с нуля, он становится `Healthy`. Снова смотрим записи — обе на месте. PostgreSQL хранит файлы в подключённом томе, а не внутри контейнера, поэтому новый контейнер подключил тот же том и нашёл там старую базу.
<img width="859" height="41" alt="Снимок экрана — 2026-12-02 в 11 11 59" src="https://github.com/user-attachments/assets/4354b11c-2817-4a4a-8659-aa238dbd822b" />
<img width="860" height="151" alt="Снимок экрана — 2026-12-02 в 11 12 03" src="https://github.com/user-attachments/assets/2e08664c-f235-47b8-abf3-42c29a306fa4" />
<img width="855" height="165" alt="Снимок экрана — 2026-12-02 в 11 12 10" src="https://github.com/user-attachments/assets/f4d9b032-446f-4080-a701-897efb222394" />
<img width="860" height="247" alt="Снимок экрана — 2026-12-02 в 11 12 14" src="https://github.com/user-attachments/assets/cad2bf8b-7138-4f9a-a454-5a2e560dbfcb" />

## 2. Фронт не видит базу

```bash
docker compose exec frontend nc -zv -w 3 db 5432
```

```
nc: bad address 'db'
```

nginx даже не может узнать, по какому адресу живёт `db` — у них нет ни одной общей сети. Для контраста:

```bash
docker compose exec backend python -c "import socket; socket.create_connection(('db', 5432), 3); print('db доступна из backend')"
# db доступна из backend

docker compose exec frontend wget -qO- http://backend:5000/api/health
# {"backend":"backend","status":"ok"}
```

Фронт видит бэкенд, бэкенд видит базу, а напрямую фронт до базы не достаёт — ровно как требовалось.

<img width="856" height="101" alt="Снимок экрана — 2026-12-02 в 11 15 56" src="https://github.com/user-attachments/assets/1f1fcc06-df5e-4636-b712-c5cc554e049c" />
<img width="856" height="78" alt="Снимок экрана — 2026-12-02 в 11 16 00" src="https://github.com/user-attachments/assets/3b5fdb41-d4df-495a-8309-623bb0fb1bdd" />


---

# Со звёздочкой, часть 1 — самовосстановление

Что настроено: `healthcheck` у всех трёх сервисов, `restart: unless-stopped`, `depends_on` с условием `service_healthy`. Бэкенд сам переподключается после падения базы, потому что `app.py` открывает новое соединение с базой на каждый запрос (`psycopg2.connect(**DB_CONFIG)`), а не держит одно вечное.

## Демонстрация

В одном терминале — цикл, который каждую секунду дёргает `/api/health`:

```bash
while true; do date +%T; curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/api/health; sleep 1; done
```

```
00:47:25   200
00:47:26   200
```

В другом терминале роняем базу жёстко:

```bash
docker compose exec db sh -c "kill 1"
```

`kill 1` посылает сигнал главному процессу контейнера (`postgres`), контейнер завершается — как будто база упала сама.

В цикле проверки видно:

```
00:47:35   200
00:47:36   503   ← базы в этот момент нет
00:47:37   200   ← уже вернулась
00:47:38   200
```

Один `503` (бэкенд жив, но базы нет, честно отвечает «database unavailable»), а через секунду снова `200`. Руками никто ничего не перезапускал.

<img width="860" height="102" alt="Снимок экрана — 2026-12-02 в 11 16 49" src="https://github.com/user-attachments/assets/13a5ed8c-d537-4343-8f34-cb1692d33cfe" />

<img width="303" height="224" alt="Снимок экрана — 2026-12-02 в 11 16 53" src="https://github.com/user-attachments/assets/637ead73-9b7a-404d-b90e-a46fee8cea39" />

```bash
docker compose ps
```

```
NAME           STATUS                PORTS
laba2-db-1     Up About a minute (healthy)
```

`CREATED` у этого контейнера показывает время создания ещё в самом начале — это тот же контейнер, Docker просто перезапустил его сам.

```bash
docker compose logs db --tail 30
```

```
db-1  | ... received smart shutdown request
db-1  | ... database system is shut down
db-1  | ... starting PostgreSQL ...
db-1  | ... database system is ready to accept connections
```

От `shutdown request` до `ready to accept connections` прошло меньше 0,2 секунды.

<img width="856" height="65" alt="Снимок экрана — 2026-12-02 в 11 17 51" src="https://github.com/user-attachments/assets/7e467187-7e6a-4549-8b41-80499e4f90f4" />

<img width="858" height="317" alt="Снимок экрана — 2026-12-02 в 11 18 01" src="https://github.com/user-attachments/assets/de8d8834-93e1-4d41-b5bc-d49cd05ef4b3" />

---

# Со звёздочкой, часть 2 — лимиты под нагрузкой

## Нагрузка без лимитов

```bash
docker stats --no-stream
```

```
NAME                 CPU %   MEM USAGE / LIMIT    MEM %
laba2-frontend-1     0.00%   18.54MiB / 15.35GiB   0.12%
laba2-backend-1      0.03%   28.52MiB / 15.35GiB   0.18%
laba2-db-1           8.85%   42.61MiB / 15.35GiB   0.27%
```

## Пробуем лимит на бэкенде

```yaml
backend:
  cpus: "0.10"
  mem_limit: 128m
  memswap_limit: 128m
```

`cpus: "0.10"` разрешает примерно десятую часть ядра. Дали нагрузку — 8 параллельных серий по 100 запросов на `/api/health`:

```bash
for i in {1..8}; do
  ( for j in {1..100}; do
      curl -fsS --max-time 10 -o /dev/null http://localhost:8080/api/health
    done ) &
done
wait
```

```bash
docker stats laba2-backend-1
```

```
CPU %   MEM USAGE / LIMIT   MEM %
9.63%   33.33MiB / 128MiB   26.04%
```

CPU вырос до ~9,6% — почти впритык к лимиту в 10%.


<img width="735" height="55" alt="Снимок экрана — 2026-12-02 в 11 19 17" src="https://github.com/user-attachments/assets/d255d66e-d461-4006-b802-4da609c01153" />

<img width="736" height="71" alt="Снимок экрана — 2026-12-02 в 11 19 23" src="https://github.com/user-attachments/assets/53ada803-f554-4f89-bf4b-fdcb08333681" />

### Поймали троттлинг

```bash
docker exec laba2-backend-1 cat /sys/fs/cgroup/cpu.stat
```

```
nr_periods 2738
nr_throttled 2529
throttled_usec 566967412
```

`nr_throttled 2529` из `nr_periods 2738` — около 92% периодов, в которых бэкенд исчерпал квоту CPU. Лимит в 0.10 ядра слишком тесный.

<img width="742" height="174" alt="Снимок экрана — 2026-12-02 в 11 20 01" src="https://github.com/user-attachments/assets/a512cfcb-9ca7-418b-b181-87b3d86ee571" />


### Поймали OOM

```yaml
backend:
  mem_limit: 36m
  memswap_limit: 36m
```

```bash
docker events --filter event=oom \
  --filter label=com.docker.compose.project=laba2 \
  --filter label=com.docker.compose.service=backend
```

При лимите 36 МиБ Docker несколько раз зарегистрировал `oom` ещё до ручной нагрузки — памяти не хватало даже в простое. Вернули лимит на 128 МиБ — новых OOM не было.

<img width="556" height="278" alt="Снимок экрана — 2026-12-02 в 11 20 28" src="https://github.com/user-attachments/assets/67676a7b-cc4f-4dad-9eeb-3a43a630a17e" />

<img width="736" height="62" alt="Снимок экрана — 2026-12-02 в 11 20 41" src="https://github.com/user-attachments/assets/d93195e1-0047-40a5-ba9b-39937da8abbd" />

## Итоговые лимиты

```yaml
backend:
  cpus: "0.50"
  mem_limit: 128m
  memswap_limit: 128m

db:
  cpus: "1.00"
  mem_limit: 256m
  memswap_limit: 256m

frontend:
  cpus: "0.25"
  mem_limit: 64m
  memswap_limit: 64m
```

Повторили нагрузку и сверили коды ответов:

```bash
( for i in {1..8}; do
    ( for j in {1..100}; do
        curl -s --max-time 10 -o /dev/null -w "%{http_code}\n" http://localhost:8080/api/health
      done ) &
  done
  wait ) | sort | uniq -c
```

```
    800 200
```

Все 800 запросов получили `200`. Бэкенд использовал 49,64% CPU (из лимита 50%) и 30,62 МиБ памяти (из лимита 128 МиБ) — близко к потолку по CPU, но с запасом по памяти.

<img width="453" height="484" alt="Снимок экрана — 2026-12-02 в 11 23 09" src="https://github.com/user-attachments/assets/7e0e975f-0855-4d9a-8cd5-e55c7d3d04a9" />

<img width="737" height="307" alt="Снимок экрана — 2026-12-02 в 11 23 43" src="https://github.com/user-attachments/assets/5b91aeab-5c2e-4d15-b716-56631fc9b62a" />

| Лимит | Результат |
|---|---|
| CPU 0.10, память 128 MiB | Троттлинг: 92% периодов упирались в квоту CPU |
| Память 36 MiB | OOM ещё до ручной нагрузки |
| CPU 0.50, память 128 MiB | Стабильно: 800/800 запросов `200` |

---

# Итог

Мы собрали пайплайн из двух образов и одного compose-стека:

- **Плохой образ** нарочно собран с нарушением базовых практик: `python:latest`, `COPY . .` до установки зависимостей, отсутствие `.dockerignore`, запуск от root, отсутствие `HEALTHCHECK`, единая стадия сборки.
- **Хороший образ** всё это исправляет: зафиксированная версия `python:3.13.18-slim-trixie`, multi-stage build, `.dockerignore`, отдельный `appuser`, `HEALTHCHECK` через стандартную библиотеку. Разница: **249 МБ против 1,69 ГБ**, пересборка после правки одной строки — **2,6 секунды против 11,9**.
- **Docker Compose** поднимает весь стек одной командой, сервисы находят друг друга по имени, данные в именованном томе переживают удаление контейнера базы, а сетевая изоляция не даёт фронту напрямую достучаться до БД.
- **Самовосстановление.** `healthcheck` + `depends_on: service_healthy` + `restart: unless-stopped` дают стеку умение пережить падение базы без вмешательства человека: один `503` и дальше снова `200`.
- **Лимиты под нагрузкой.** Слишком тесные лимиты дают предсказуемые симптомы (троттлинг, OOM), а правильно подобранные значения держат нагрузку без единой ошибки.

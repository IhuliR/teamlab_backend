# TeamLab

TeamLab — платформа для формирования команд под pet-, учебные и некоммерческие проекты. Владелец создаёт проект и ищет участников на конкретные роли, а участник находит подходящие проекты и откликается на них.

## Проект и текущий статус

TeamLab развивается как командный продуктовый проект. Backend и frontend находятся в отдельных репозиториях:

* **Backend (этот репозиторий)** — Django/DRF API, доменная модель, аутентификация, permissions и основная бизнес-логика.
* **Frontend** — [TeamLab-Frontend](https://github.com/distinkt-dd/TeamLab-Frontend), разрабатывается отдельной frontend-командой на React и TypeScript.

Основной backend-функционал уже реализован. Текущий этап проекта — frontend-разработка и интеграция с готовым API, поэтому основная ежедневная активность сейчас находится во frontend-репозитории и его development-ветках. Backend продолжает обновляться по мере интеграции, уточнения API-контракта и исправления ошибок.

Команда проекта: Team Lead / Backend Developer, 3 frontend-разработчика и 1 дизайнер.

## Возможности

- регистрация пользователей и JWT-аутентификация;
- публичные каталоги проектов и участников с поиском и фильтрацией;
- профили пользователей, навыки, специализации, портфолио и избранные проекты;
- создание проектов вместе с ролями и требованиями к навыкам;
- заявки участников и приглашения владельцев с принятием или отклонением;
- учёт участия в команде, выход участника и исключение владельцем;
- системные справочники областей, специализаций и навыков;
- read-only уведомления о заявках и приглашениях, ожидающих решения.

## Backend: ключевые решения

- Основной workflow разделён на четыре сущности: `Project → ProjectRole → RoleInterest → ProjectMembership`.
- Applications и invitations используют одну модель `RoleInterest`; направление взаимодействия задаёт `source`, а жизненный цикл — `status`.
- Принятие `RoleInterest` и создание связанного `ProjectMembership` выполняются в одной транзакции. Напрямую создать membership через публичный API нельзя.
- Backend подбирает роль проекта по специализации участника. В одном проекте одна специализация представлена не более чем одной ролью, при этом на роли может быть несколько участников.
- Права зависят от сценария: owner управляет только своими проектами и обрабатывает входящие заявки, а приглашение принимает или отклоняет приглашённый participant.
- Каталоги проектов и пользователей поддерживают поиск и фильтрацию по областям, специализациям и навыкам; связанные выборки защищены от дубликатов.
- Ответы project detail и публичного профиля содержат вычисляемый пользовательский контекст: подходящую роль, текущую заявку или приглашение, membership и доступность контактов.
- JWT настроен с rotation refresh-токенов и blacklist; demo seed и API-тесты покрывают основные пользовательские и доменные сценарии.

## Стек

- **Backend:** Python, Django 5.1, Django REST Framework, Simple JWT, django-filter, django-cors-headers.
- **Runtime:** Docker Compose с Django, PostgreSQL 17, Redis 7, Celery Worker и Celery Beat.
- **Object storage:** Yandex Object Storage (S3-совместимый), `boto3` и `django-storages`.
- **Testing:** pytest, pytest-django.
- **API contract:** OpenAPI 3.0, Postman collection.

Версии зависимостей зафиксированы в [`teamlab_backend/requirements.txt`](teamlab_backend/requirements.txt).

## Доменная модель

```text
Project → ProjectRole → RoleInterest → ProjectMembership
```

`ProjectRole` описывает специализацию и задачи внутри проекта, а не единственное свободное место. `RoleInterest` представляет как отклик участника, так и приглашение владельца. `ProjectMembership` фиксирует участие и создаётся только после принятия заявки или приглашения.

Подробности и инварианты: [Domain model](docs/DOMAIN_MODEL.md).

## Структура проекта

```text
teamlab_backend/     Django-проект, приложения и management commands
tests/               API- и доменные тесты
docs/                архитектура, доменная модель и API-документация
postman_collection/  коллекция и локальное окружение Postman
```

Основные Django apps:

- `users` — пользователи, профили, навыки, портфолио и избранное;
- `projects` — проекты, роли, заявки, приглашения и участие;
- `api` — serializers, filters, views, маршруты и demo seed.

## Локальный запуск в Docker

Требуются Docker Engine с Compose v2.20+ либо актуальный Docker Desktop.
Python, PostgreSQL и Redis на хосте устанавливать не нужно.

```bash
git clone https://github.com/IhuliR/teamlab_backend.git
cd teamlab_backend
cp .env.example .env
```

Замените в `.env` как минимум `SECRET_KEY`, `POSTGRES_PASSWORD` и параметры
Yandex Object Storage. `.env` содержит секреты и не должен попадать в Git.
Значения `DB_HOST=localhost`, `DB_PORT=5433` и локальный Redis URL нужны только
для необязательного запуска команд с хоста. В контейнерах Compose автоматически
использует `db:5432` и `redis:6379`.

Поднимите весь backend одной командой из корня репозитория:

```bash
docker compose up -d --build
```

Compose запускает:

- `db` — PostgreSQL 17 с постоянным volume `postgres_data`;
- `redis` — Redis 7;
- `backend` — миграции и Django API на `http://localhost:8000`;
- `worker` — Celery Worker с Linux `prefork` и concurrency 2 по умолчанию;
- `beat` — единственный Celery Beat для recovery и cleanup-задач.

Worker и Beat ждут успешных миграций и healthcheck backend, поэтому миграции
не запускаются параллельно несколькими сервисами. Исходный код подключён в
контейнеры bind mount'ами: Gunicorn подхватывает изменения после перезапуска
backend-контейнера, а при изменении зависимостей образ нужно пересобрать.
Перед запуском Gunicorn backend применяет миграции и собирает staticfiles;
в локальном режиме Django раздаёт их для ReDoc без отдельного Nginx.

Полезные команды:

```bash
# Статус и логи
docker compose ps
docker compose logs -f backend worker beat

# Пересборка после изменения requirements.txt или Dockerfile
docker compose up -d --build

# Остановка без удаления PostgreSQL volume
docker compose down

# Миграции и demo-данные
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py seed_demo_data

# Django shell и системные проверки
docker compose exec backend python manage.py shell
docker compose exec backend python manage.py check
docker compose exec backend python manage.py makemigrations --check --dry-run

# Тесты
docker compose exec backend pytest -c /workspace/pytest.ini /workspace/tests

# Celery
docker compose exec worker celery -A teamlab_backend inspect ping
docker compose exec worker celery -A teamlab_backend inspect registered
```

PostgreSQL доступен локальным GUI-инструментам через `localhost:5433`, Redis —
через `localhost:6380`. Порты можно изменить переменными `POSTGRES_HOST_PORT`,
`REDIS_HOST_PORT` и `BACKEND_PORT` в `.env`. Данные PostgreSQL сохраняются после
`docker compose down`; не используйте `docker compose down -v`, если данные нужны.

### macOS и Windows

Используйте Docker Desktop и разрешите file sharing для каталога репозитория.
Команды Compose одинаковы в Terminal, PowerShell и WSL2. На macOS и Windows
bind mounts могут работать медленнее, чем на Linux; хранение репозитория внутри
WSL2 обычно ускоряет работу на Windows. Если порты заняты, меняйте только внешние
`*_HOST_PORT`: внутренние адреса сервисов менять не требуется.

### Отличия будущего production-деплоя

Текущий Compose предназначен для разработки: он использует `DEBUG=True`, Gunicorn
и bind mounts исходного кода. Перед production-деплоем на Linux нужны
`DEBUG=False`, реальные hosts/origins,
TLS и reverse proxy, сборка static, отдельное управление секретами, резервное
копирование PostgreSQL, мониторинг и политика обновления образов. Production не
должен монтировать исходный код с хоста. Worker может использовать тот же образ,
но concurrency и ресурсы следует настроить под сервер. Beat должен оставаться в
единственном экземпляре.

`seed_demo_data` создаёт воспроизводимый набор данных для локальной разработки, frontend-интеграции и Postman. Локальные demo credentials:

```text
demo_owner / DemoPass123!
demo_backend / DemoPass123!
demo_designer / DemoPass123!
demo_member / DemoPass123!
```

## Инфраструктура изображений

Готовые изображения хранятся в приватном Yandex Object Storage через `boto3`
и `django-storages`. PostgreSQL хранит upload-сессии и их статусы, Redis служит
брокером, Celery Worker обрабатывает изображения, а Celery Beat восстанавливает
зависшие задачи и повторно запускает очистку заменённых файлов.

Создайте приватный бакет, сервисный аккаунт с ролью `storage.editor` на бакет
или каталог и статический ключ доступа. Секретный ключ храните только в `.env`.

Добавьте в `.env` значения, выданные Yandex Cloud:

```env
AWS_ACCESS_KEY_ID=<static-access-key-id>
AWS_SECRET_ACCESS_KEY=<static-access-key-secret>
AWS_STORAGE_BUCKET_NAME=<bucket-name>
AWS_S3_ENDPOINT_URL=https://storage.yandexcloud.net
AWS_S3_REGION_NAME=ru-central1
```

В CORS бакета разрешите локальные origins `http://localhost:5173` и
`http://127.0.0.1:5173`, методы `POST`, `GET` и `HEAD` и allowed headers `*`.
Production origin добавляется отдельно. Не открывайте публичную запись в бакет:
frontend получает короткоживущий presigned POST от backend.

Добавьте Lifecycle Rule для префикса `temporary/` с удалением через 1 день. Worker
обычно удаляет временный объект сразу после обработки, а правило удаляет остатки
оборванных и неподтверждённых загрузок.

Поток изображения: presigned POST в `temporary/` → проверка размера, MIME и ETag →
Celery/Pillow → основной WebP исходных размеров и WebP-миниатюра 256x256 в
`media/` → привязка к пользователю, проекту или портфолио. Поддерживаются JPEG,
PNG и WebP; максимальная сторона — 2048 px. Signed URL готовых файлов действует
1 час. При замене прежняя загрузка становится `superseded`; Worker удаляет оба
готовых объекта с повторами, а Beat каждые 10 минут подбирает пропущенную очистку.

`media_s3` используется только новым image lifecycle. `default` остаётся локальным
`FileSystemStorage`, поэтому legacy Base64-поля и локальный `media/` совместимы с
существующим API.

Быстрая локальная проверка:

```bash
docker compose ps
docker compose exec db sh -c 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
docker compose exec redis redis-cli ping
docker compose exec backend python manage.py check
```

При запущенном Worker команда должна вернуть ответ узла Celery:

```bash
docker compose exec worker celery -A teamlab_backend inspect ping
```

Полный клиентский сценарий описан в
[инструкции по интеграции изображений](docs/IMAGE_UPLOADS_FRONTEND.md).

## API

Локальный base URL: `http://127.0.0.1:8000/api/v1`.

API сгруппирован вокруг auth, users, projects, project roles, dictionaries, role interests и memberships. Основные переходы состояния оформлены отдельными action endpoints:

```text
POST /api/v1/role-interests/{interest_id}/accept/
POST /api/v1/role-interests/{interest_id}/reject/
POST /api/v1/project-memberships/{membership_id}/leave/
POST /api/v1/project-memberships/{membership_id}/remove/
```

Полное описание ресурсов и параметров находится в [API guide](docs/API_GUIDE.md) и [OpenAPI schema](docs/api/teamlab_api_schema_8.yml). После локального запуска схема также доступна через ReDoc: `http://127.0.0.1:8000/redoc/`.

## Тестирование

В запущенном Docker-контуре из корня репозитория:

```bash
docker compose exec backend pytest -c /workspace/pytest.ini /workspace/tests
```

Тесты проверяют auth и JWT rotation, публичные и приватные представления, ownership и permissions, фильтрацию, applications/invitations, переход к membership, портфолио и избранное.

## Документация

- [Project overview](docs/PROJECT_OVERVIEW.md)
- [Domain model](docs/DOMAIN_MODEL.md)
- [Backend architecture](docs/ARCHITECTURE.md)
- [API guide](docs/API_GUIDE.md)
- [Frontend integration](docs/FRONTEND_INTEGRATION.md)
- [Image uploads: frontend integration](docs/IMAGE_UPLOADS_FRONTEND.md)
- [OpenAPI schema](docs/api/teamlab_api_schema_8.yml)
- [Postman collection](postman_collection/teamlab.postman_collection.json)

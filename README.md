# Инфраструктурный стек

Один compose-файл поднимает: **MongoDB 8.0**, **Redis 8**, **RabbitMQ 4** (с management-UI), **SeaweedFS** (S3-хранилище), **PostgreSQL 18** и **pgAdmin 4**; опционально — независимую **MongoDB 9.0** и **MinIO** (см. «Объектное хранилище»). Все пароли и порты — в `.env`.

## Запуск

```bash
bash generate-env.sh      # Linux/macOS: создаёт .env со сгенерированными паролями
# .\generate-env.ps1      # то же самое на Windows (PowerShell)
docker compose up -d
docker compose ps         # дождаться статуса healthy у всех сервисов
```

Скрипт не перезаписывает существующий `.env` (чтобы не оторвать пароли от уже созданных данных) — для пересоздания добавьте `--force` / `-Force`.

`.env` не коммитится в git (см. `.gitignore`).

## Порты и строки подключения

| Сервис        | Порт  | Подключение                                  |
| ------------- | ----- | -------------------------------------------- |
| MongoDB       | 27017 | `mongodb://root:<пароль>@<host>:27017/?authSource=admin&directConnection=true` |
| MongoDB 9 (профиль mongodb9) | 27018 | `mongodb://root:<MONGO9_ROOT_PASSWORD>@<host>:27018/?authSource=admin&directConnection=true` |
| Redis         | 6379  | `redis://:<пароль>@<host>:6379/0`            |
| RabbitMQ AMQP | 5672  | `amqp://admin:<пароль>@<host>:5672/`         |
| RabbitMQ UI   | 15672 | `http://<host>:15672`                        |
| SeaweedFS S3  | 8333  | endpoint для S3 SDK, ключи — SEAWEEDFS_USER/PASSWORD, path-style |
| SeaweedFS UI  | 23646 | `http://<host>:23646` — веб-админка (бакеты, файлы, ключи) |
| MinIO S3 API (опция) | 9000 | endpoint для S3 SDK, access key = root user |
| MinIO Console (опция) | 9001 | `http://<host>:9001`                    |
| PostgreSQL    | 5432  | `postgresql://postgres:<пароль>@<host>:5432/postgres` |
| pgAdmin       | 5050  | `http://<host>:5050`, логин — PGADMIN_EMAIL          |
| Grafana (профиль monitoring) | 3000 | `http://<host>:3000`, логин — GRAFANA_USER |
| Prometheus (профиль monitoring) | 9090 | `http://<host>:9090` — UI и API запросов |

## Отключение ненужных сервисов

Состав стека задаёт `COMPOSE_PROFILES` в `.env` (каждый сервис — в одноимённом compose-профиле). Уберите из списка то, что этому серверу не нужно, и примените:

```bash
# в .env:  COMPOSE_PROFILES=mongodb,redis,rabbitmq,postgres   (пример: без minio и pgadmin)
bash deploy/apply-profiles.sh   # остановит выключенное, поднимет включённое
```

В `.env` достаточно учётных данных для выбранных сервисов. Например, для одного Redis нужны `COMPOSE_PROFILES=redis` и `REDIS_PASSWORD`. Если обязательное значение пропущено, `docker compose up -d --wait` сообщит о сбое запуска, а `docker compose logs <сервис>` покажет имя переменной.

Данные выключенного сервиса остаются в volume: вернуть сервис = вернуть его в список и снова применить. Обычный `docker compose up -d` выключенное **не остановит** (compose не считает такие контейнеры сиротами) — поэтому и нужен `apply-profiles.sh`; автодеплой выполняет то же приведение состава на каждом деплое. Все команды дальше видят только включённый набор: `ps`, `logs`, `backup.sh` (состав копии фиксируется в её `manifest.txt`), `restore.sh`. pgAdmin работает и без `postgres` — им можно управлять внешними базами.

В `.env`, созданном до появления этой настройки, переменной нет, а без неё активный набор пуст. Автодеплой дописывает недостающие переменные сам (`deploy/ensure-env.sh` — прежний состав сервисов и недостающие креды); при ручном обновлении возьмите строки из `.env.example`.

## MongoDB 9 (опционально)

Основная MongoDB 8.0 работает в профиле `mongodb` (сервис `mongodb`, replica set `rs0`). Для запуска MongoDB 9.0 задайте `MONGO9_ROOT_USER` и `MONGO9_ROOT_PASSWORD` в `.env` и добавьте `mongodb9` в `COMPOSE_PROFILES`.

```bash
# Для старого .env: добавить отсутствующие MONGO9_* без смены существующих значений
bash deploy/ensure-env.sh
# в .env: COMPOSE_PROFILES=mongodb,mongodb9,redis,rabbitmq,seaweedfs,postgres,pgadmin
bash deploy/apply-profiles.sh
```

Сервис `mongodb9` использует replica set `rs9` и отдельные тома `mongo9_data`, `mongo9_config`, `mongo9_keyfile`. Снаружи доступен порт `MONGO9_PORT` (по умолчанию `27018`), внутри сети — `mongodb9:27017`:

```text
mongodb://root:<MONGO9_ROOT_PASSWORD>@mongodb9:27017/?replicaSet=rs9&authSource=admin
```

Можно оставить только `mongodb9`, убрав `mongodb` из списка профилей. Новая база создаётся пустой со штатным FCV MongoDB 9; перенос данных и переключение приложений выполняются отдельно. Каждая версия хранит собственные данные и бэкапы. После выключения профиля его тома сохраняются.

## Мониторинг (опционально)

Профиль `monitoring` поднимает Prometheus + Grafana с экспортерами: node-exporter (CPU/RAM/диск/сеть хоста), cAdvisor (метрики каждого контейнера), redis/postgres/mongodb-экспортеры; MongoDB 9 имеет отдельный `mongodb9-exporter` и цель `mongodb9`. RabbitMQ и SeaweedFS отдают метрики нативно. В состав по умолчанию не входит — это ещё ~0.5–0.7 ГБ RAM. Включить:

```bash
# в .env: добавить monitoring в COMPOSE_PROFILES
bash deploy/apply-profiles.sh
```

- **Grafana** — `http://<host>:3000`. Дашборд «Обзор стека» (статусы таргетов, хост, контейнеры) провижнится из `monitoring/grafana/dashboards/` автоматически; свои дашборды экспортируйте туда же JSON-ом — они попадут в git и на все серверы. Готовые дашборды сообщества (Dashboards → New → Import, по ID): 1860 — Node Exporter Full, 14282 — cAdvisor, 763 — Redis, 9628 — PostgreSQL, 2583 — MongoDB, 10991 — RabbitMQ.
- **Prometheus** — `http://<host>:9090`. При выключенной базе её экспортёр остаётся доступен, а метрика `redis_up`, `pg_up` или `mongodb_up` равна `0`. Prometheus помечает прямые цели RabbitMQ и SeaweedFS как `down`, когда эти сервисы выключены. Для метрик MongoDB 9 включите оба профиля, `mongodb9` и `monitoring`. Метрики хранятся до 15 дней и занимают до 2 ГБ.
- Экспортеры наружу не публикуются (только внутри docker-сети). Метрики в онлайн-бэкап не входят (эфемерные данные); volumes Prometheus и Grafana попадают в `backup-cold.sh` как и все остальные.

## Доступ снаружи

По умолчанию `BIND_IP=127.0.0.1` — порты видны только с самого сервера. Варианты:

- **SSH-туннель** (например, для веб-интерфейсов): `ssh -L 15672:127.0.0.1:15672 user@server`
- **Открыть наружу**: поставить `BIND_IP=0.0.0.0` в `.env` и обязательно ограничить доступ фаерволом, например `ufw allow from <IP приложения> to any port 27017`

## Подключение приложений из других compose-проектов

Сеть стека имеет фиксированное имя `services_backend`. В compose-файле приложения:

```yaml
services:
  app:
    networks: [services_backend]

networks:
  services_backend:
    external: true
```

Внутри сети сервисы доступны по именам сервисов: `mongodb:27017`, `redis:6379`, `rabbitmq:5672`, `seaweedfs:8333`, `postgres:5432` (а также `mongodb9:27017` и `minio:9000`, если включены). Команды внутри контейнера: `docker compose exec <service> ...`.

MongoDB изнутри сети подключайте с указанием replica set:

```
mongodb://root:<пароль>@mongodb:27017/?replicaSet=rs0&authSource=admin
```

## Деплой на сервер

Сервер за VPN, поэтому деплой — pull-моделью: сервер сам подтягивает `main` по systemd-таймеру. GitHub Actions остаётся только для CI (`deploy.yml` заготовлен на случай, если сервер станет доступен раннерам).

Первичная установка (один раз, на сервере):

```bash
sudo mkdir -p /opt/infra && sudo chown "$USER" /opt/infra
git clone https://github.com/sheridansss/infra.git /opt/infra
cd /opt/infra
bash generate-env.sh                 # пароли; при необходимости поправьте BIND_IP/порты
docker compose up -d --wait
bash deploy/install-autodeploy.sh    # systemd-таймер автодеплоя (по умолчанию каждые 2 мин)
```

Дальше каждый push в `main` приезжает на сервер в течение пары минут. Автодеплой не трогает `.env` и `backup/` (они не в git) и ничего не удаляет. Логи: `journalctl -u infra-autodeploy.service -f`. Выключить и удалить таймер: `bash deploy/uninstall-autodeploy.sh` (репозиторий и стек остаются).

Задеплоить немедленно, не дожидаясь таймера (с машины с VPN-доступом):

```bash
bash deploy/deploy-now.sh user@server           # Linux/macOS/Git Bash
.\deploy\deploy-now.ps1 -Server user@server     # Windows PowerShell
```

## Бэкапы и восстановление

Два скрипта под разные задачи:

- **`backup.sh`** — регулярный онлайн-бэкап штатными инструментами, стек продолжает работать: `mongodump --oplog`, `pg_dumpall`, RDB-снапшот Redis, definitions RabbitMQ (пользователи, vhosts, очереди, биндинги — сообщения не бэкапятся), S3-зеркала бакетов SeaweedFS (одноразовым rclone-контейнером `s3-client`) и MinIO. Бэкапятся только сервисы, включённые в `COMPOSE_PROFILES` (состав копии — в её `manifest.txt`). Результат — `backup/<дата_время>/`, хранятся последние 7 копий (число — переменной `BACKUP_KEEP`).
- **`backup-cold.sh`** — холодный бэкап: останавливает стек и архивирует все volumes 1-в-1, включая то, чего нет в онлайн-бэкапе (настройки pgAdmin, IAM-пользователи и политики MinIO). Для переезда на другой сервер и точки отката перед мажорным обновлением. Ротации нет — каталоги `backup/cold-*` удаляются вручную.

Ночной бэкап по systemd-таймеру (на сервере, по умолчанию в 03:30):

```bash
bash deploy/install-backup-timer.sh        # своё расписание: ... "*-*-* 04:00:00"
bash deploy/uninstall-backup-timer.sh      # выключить таймер (backup/ не трогает)
```

Каталог `backup/` не в git и автодеплоем не затрагивается.

### Выгрузка наружу

Бэкап на том же диске не защищает от гибели сервера. Задайте `BACKUP_REMOTE` в `.env` — и каждый запуск `backup.sh` (в том числе по таймеру) будет заканчиваться зеркалированием `backup/` во внешнее хранилище; вручную — `bash backup-sync.sh`:

```bash
BACKUP_REMOTE=s3:bucket/infra-backup    # rclone-remote: сначала rclone config на сервере
BACKUP_REMOTE=user@host:/backups/infra  # rsync по SSH: ключ без пароля, каталог должен существовать
BACKUP_REMOTE=/mnt/nas/infra            # rsync в примонтированный каталог (NAS)
```

Это зеркало 1-в-1: ротация применяется и к удалённой копии, удалённый локально `cold-*` исчезнет и там. Пустой локальный `backup/` внешнюю копию не затирает — скрипт откажется выгружать. Дампы содержат данные БД, поэтому хранилище должно быть приватным.

Вернуть бэкапы на новый сервер: `rclone copy s3:bucket/infra-backup backup/` либо `rsync -a user@host:/backups/infra/ backup/`.

### Восстановление из backup.sh

Штатный путь — `restore.sh`: он повторяет проверенные процедуры и перед началом показывает, что будет перезаписано, с подтверждением (`--yes` — для неинтерактивного запуска):

```bash
bash restore.sh latest                                 # весь стек из свежайшей копии
bash restore.sh backup/2026-07-30_233443 redis postgres  # выборочно, из конкретной
bash restore.sh latest mongodb9                       # только MongoDB 9
bash restore.sh backup/2026-07-30_233443 mongodb        # MongoDB 8 из старой копии
```

По сервисам: MongoDB 8 и 9 — `mongorestore --drop --oplogReplay` (коллекции заменяются); PostgreSQL — пересоздание кластера (volume) и загрузка `pg_dumpall` (сообщение `role "postgres" already exists` — норма); Redis — загрузка RDB-снапшота одноразовым сервером без AOF с последующим включением AOF (при включённом AOF Redis игнорирует `dump.rdb`, даже когда AOF-файлов нет); RabbitMQ — `rabbitmqctl import_definitions` поверх текущих; SeaweedFS — `rclone copy` поверх текущих; MinIO — `mc mirror --overwrite` поверх текущих.

Архивы MongoDB раздельные: `mongodb.archive.gz` для сервиса `mongodb` и `mongodb9.archive.gz` для `mongodb9`. Каждый создаётся и восстанавливается инструментами своей версии. Если в старом бэкапе нет MongoDB 9, укажите восстанавливаемые сервисы явно: без списка `restore.sh` требует архивы всех включённых сервисов и при неполной копии завершается до изменения данных. Восстановление бэкапа выполняется в соответствующий сервис; для переноса между версиями нужна отдельная процедура.

Этот же цикл «бэкап → потеря данных → restore.sh → проверка» CI гоняет на каждом коммите.

Нестандартные случаи (одна база или коллекция, перенос на другую машину) — штатными инструментами вручную: `mongorestore --nsInclude ...`, `psql -d <база>`, `mc mirror local/<бакет> ...`; готовые последовательности команд — внутри `restore.sh`.

### Восстановление из backup-cold.sh

На чистом сервере сначала создайте volumes: `docker compose up -d && docker compose down`. Затем:

```bash
docker compose down
for f in backup/cold-<дата>/*.tgz; do
  vol=$(basename "$f" .tgz)
  docker run --rm -i -v "$vol:/restore" alpine:3 \
    sh -c 'find /restore -mindepth 1 -delete && tar -xzf - -C /restore' < "$f"
done
docker compose up -d --wait
```

## Безопасность

Функциональный CI временно использует runner Ubuntu 22.04 с ядром 6.8. MongoDB 8.0 ошибочно отвергает ядро 7.0.0 в новых Ubuntu runners ([SERVER-136848](https://jira.mongodb.org/browse/SERVER-136848)); после исправления этой проверки runner можно вернуть на `ubuntu-latest`.

PostgreSQL использует официальный образ `postgres:18.7-alpine3.24`, закреплённый по digest. В образ входит обновление `brotli-libs` с исправлением [CVE-2026-111497](https://security.alpinelinux.org/vuln/CVE-2026-111497). Перед обновлением до 18.7 сверяйтесь с [примечаниями к релизу](https://www.postgresql.org/docs/release/18.7/) для определения индексов, которым после обновления нужен `REINDEX`.

- **CVE-скан образов** (`security.yml`, Trivy) — на push/PR и еженедельно по расписанию. CI валят только CRITICAL-находки с доступным фиксом; HIGH показываются информационно (в официальных образах они часто неустранимы со своей стороны — например, уязвимости в вшитом бинаре `gosu`); EOL-образ MinIO — целиком report-only. Осознанно принятые находки перечислены в `.trivyignore`, каждая с обоснованием и условием удаления.
- **Скан секретов** в файлах репозитория — тем же workflow; страховка к `.gitignore`, репозиторий публичный.
- **Misconfig-скан** (KICS) — проверки docker-compose и workflows, гейт по HIGH/MEDIUM. Осознанные исключения с обоснованиями — в `security.yml`; по его находке контейнеры получили `no-new-privileges`.
- **Dependabot** (`dependabot.yml`) — еженедельные PR с новыми тегами образов (кроме пинованного MinIO) и версиями actions. Каждый такой PR автоматически прогоняет полный CI — смоук, DR-цикл и сканы, — так что обновление приходит проверенным.

MongoDB закреплена на линиях `8.0` и `9.0`: переходы на другую major/minor-линию рассматриваются вручную, Dependabot их не предлагает. Патчи внутри линий загружаются обычным `docker compose pull`.

## Объектное хранилище: SeaweedFS и MinIO (опция)

S3-хранилище по умолчанию — **SeaweedFS** (Apache 2.0, развивается с 2014-го, еженедельные релизы): режим `weed mini` даёт S3 API, веб-админку и IAM в одном контейнере. Выбран после ухода MinIO из open source как самый зрелый свободный вариант.

**MinIO** оставлен как опция для приложений, ещё не переехавших на SeaweedFS: community-репозиторий больше не поддерживается и заархивирован. Используется `RELEASE.2025-04-22T22-12-26Z` — последний релиз с полноценной веб-консолью; обновлений безопасности для него не будет, поэтому по умолчанию он выключен. Включить: добавить `minio` в `COMPOSE_PROFILES` и `bash deploy/apply-profiles.sh`.

Исходный образ `minio/minio` больше недоступен в Docker Hub. Его сохранённая копия опубликована в публичном пакете [ghcr.io/sheridansss/minio](https://github.com/users/sheridansss/packages/container/package/minio): скачивание не требует авторизации. Это неизменённый образ исходного релиза для **linux/amd64**; другие архитектуры зеркало не содержит. В `docker-compose.yml` указаны и тег релиза, и точный digest, чтобы перезапуск использовал ту же сборку. MinIO по-прежнему сканируется информационно, а Dependabot не обновляет архивное зеркало.

На исходной машине, с которой опубликовано зеркало, дополнительная копия образа сохранена в `backup/images/minio-RELEASE.2025-04-22T22-12-26Z-linux-amd64.tar`; рядом лежит файл `.sha256` для проверки целостности. Каталог `backup/` не попадает в Git. Восстановить образ из этой копии можно командой `docker image load --input <путь-к-архиву>`.

Перенести данные приложения из MinIO в SeaweedFS (оба включены; бакеты создадутся сами):

```bash
docker compose exec minio sh -c 'mc alias set src http://localhost:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD" > /dev/null \
  && mc alias set dst http://seaweedfs:8333 <SEAWEEDFS_USER> <SEAWEEDFS_PASSWORD> > /dev/null \
  && mc mirror src/<бакет> dst/<бакет>'
```

После переноса переключите приложение на endpoint `seaweedfs:8333` (path-style) с ключами `SEAWEEDFS_USER`/`SEAWEEDFS_PASSWORD`.

## Обслуживание

```bash
docker compose logs -f <service>     # логи
docker compose pull && docker compose up -d   # обновление образов (кроме MinIO — он пинован)
docker compose down                  # остановка, данные остаются в volumes
docker compose down -v               # УДАЛИТ и данные
```

Бэкапы — `backup.sh` и `backup-cold.sh`, см. раздел выше.

## Нюансы

- **MongoDB**: обе версии работают как независимые single-node replica set — `rs0` для 8.0 и `rs9` для 9.0; транзакции и change streams доступны. keyFile генерируются автоматически отдельными сервисами `mongo-keyfile` и `mongo9-keyfile`, инициация наборов происходит в healthcheck при первом запуске. Изнутри docker-сети подключайтесь с `?replicaSet=rs0` или `?replicaSet=rs9`, снаружи (через проброшенный порт) — с `?directConnection=true`, иначе драйвер после discovery пойдёт на внутреннее имя из конфига набора и не достучится.
- **Redis**: включён AOF (`--appendonly yes`). Лимит памяти не задан — при необходимости добавьте `--maxmemory 512mb --maxmemory-policy allkeys-lru` в `command`.
- **SeaweedFS**: подключение S3 SDK — endpoint `http://seaweedfs:8333` изнутри docker-сети (снаружи — проброшенный порт 8333), path-style адресация (`forcePathStyle: true`). S3-креды берутся из `SEAWEEDFS_USER`/`SEAWEEDFS_PASSWORD` при каждом старте контейнера (проверено: смена пароля в `.env` + `docker compose up -d seaweedfs` заменяет ключ, старый перестаёт работать); отдельные ключи под приложения можно завести в веб-админке.
- **PostgreSQL**: база по умолчанию называется как пользователь (`postgres`); базы под приложения создавайте отдельно. В образе 18+ том монтируется в `/var/lib/postgresql` — не меняйте на `.../data`.
- **pgAdmin**: при первом входе добавьте сервер вручную: host `postgres`, порт `5432`, пользователь и пароль — из `.env` (pgAdmin ходит к постгресу по внутренней docker-сети, поэтому именно `postgres`, а не `localhost`).
- **Лимиты ресурсов** контейнерам можно задать через `deploy.resources.limits` в compose-файле.

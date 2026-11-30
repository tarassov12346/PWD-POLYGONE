# PWD-POLYGONE
for play with docker and not only
# 🚀 PWD-POLYGONE (Инфраструктурный оркестратор кластера)

Центральный инфраструктурный репозиторий для развёртывания, связывания и нагрузочного тестирования всей микросервисной экосистемы Тетриса в облаке (GitHub Codespaces / Play with Docker) или на локальном сервере.

---

## 📁 Структура репозитория и назначение файлов

* **`docker-compose.yml`** — декларативное описание всех 8 контейнеров экосистемы (`eureka-server`, `gateway-service`, `users-service`, `game-service`, `mongo-service`, `tetris-game`, `postgres-db`, `mongodb`). Все сервисы работают в режиме `network_mode: host` с ограничением кучи JVM `-Xmx256m` (для `game-service` порт переопределён на `SERVER_PORT=2223`, так как `2222` занят системным SSH в GitHub Codespaces).
* **`start-all.sh`** — скрипт умного поэтапного запуска кластера. В отличие от обычного `docker compose up`, исключает гонку при старте: сначала ждёт открытия TCP-портов баз данных (`5432`, `27017`) и Eureka (`1111`), затем поднимает микросервисы и опрашивает REST API Eureka (`/eureka/apps/...`), дожидаясь официального статуса `UP` от каждого узла, и только в конце открывает внешний шлюз API Gateway (`5555`).
* **`.devcontainer/devcontainer.json`** — конфигурация среды GitHub Codespaces. При создании облачного контейнера автоматически выдаёт права на исполнение скрипту `start-all.sh` (`chmod +x`) и прописывает в профиль терминала `~/.bashrc` удобные системные алиасы (`TET` и `TET-DOWN`).
* **`load-test.js`** — сценарий нагрузочного тестирования (k6) для проверки пропускной способности шлюза, микросервисов и виртуальных потоков Project Loom под параллельной нагрузкой.
* **`.github/workflows/docker-publish.yml`** — матричный пайплайн GitHub Actions (`strategy.matrix`) для пакетной сборки и публикации образов микросервисов (`eureka-microservice`, `gateway-service`, `users-service`, `mongo-service`, `game-service`) в Docker Hub при пуше в `main` (используется для централизованного перевыпуска образов при необходимости, тогда как основной CI/CD каждого сервиса теперь автономно живёт в его собственном репозитории).


---

## ⚡ Быстрый старт и управление кластером

### Вариант 1: Внутри GitHub Codespaces (рекомендуемый)
Окружение уже настроено автоматически через `.devcontainer/devcontainer.json` — достаточно ввести в терминале один из алиасов:

* **`TET`** — поэтапный запуск всего кластера с проверкой готовности через Eureka (`cd /workspaces/PWD-POLYGONE && ./start-all.sh`).
* **`TET-DOWN`** — полная остановка всех контейнеров, удаление томов БД и очистка кэша Docker (`docker compose down -v && docker system prune -f`).

### Вариант 2: На чистом сервере или локальной машине
Если репозиторий ещё не склонирован на машину:

```bash
git clone https://github.com/tarassov12346/PWD-POLYGONE
cd PWD-POLYGONE
chmod +x start-all.sh && ./start-all.sh
```

После завершения работы скрипта вся система доступна через единую точку входа **API Gateway на порту `5555`**.

---

## 🔄 Как работает автообновление контейнеров (CI/CD)

1. При `git push` в любой из репозиториев микросервисов (`USERS-microservice`, `PG-microservice`, `Mongo-microservice`, `Gateway`, `Tetris`) срабатывает их внутренний конвейер GitHub Actions (`.github/workflows/docker-publish.yml`).
2. Новый образ собирается и загружается в **Docker Hub (`tarassov12346/...`)**.
3. Далее пайплайн через **GitHub CLI (`gh cs`)** автоматически находит активный Codespace репозитория `PWD-POLYGONE`, подключается по SSH, скачивает свежий образ (`docker compose pull`) и бесшовно перезапускает обновлённый сервис (`docker compose up -d`).

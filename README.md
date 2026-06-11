# Hello from Server

### Как запустить?

- Установить докер, если он еще не установлен на машине
- Для debian архитектуры Linux приложен скрипт устанавливающий необходимые зависимости

С помощью команд:

```bash
chmod +x install_docker.sh
./install_docker.sh
```

- Добавить необходимый .env по образцу из .env.example
  По секрету, название сервера `hello-server`, Nginx - `nginx`, а порт - `80`
- Запустить файл docker-compose.yml из корневой папки командой `docker compose -f docker-compose.yml up -d`
- Для отключения `docker compose -f docker-compose.yml down`

### Команда для проверки работоспособности

Чтобы проверить, что все работает корректно необходимо ввести команду:

`curl http://localhost` либо `curl http://localhost:80`, что в данном случае синонимично

Корректный ответ от сервера:

`Hello from Effective Mobile!`

Так же можно проверить, что сервер не торчит наружу, а доступен только через `Nginx` с помощью команды:

`curl http://localhost:8080`

Корректный ответ от сервера:

`curl: (7) Failed to connect to localhost port 8080 after 0 ms: Could not connect to server`

### Структура проекта

├── backend/
│ ├── Dockerfile
│ └── app.py
├── nginx/
│ ├── Dockerfile
│ └── nginx.conf
├── docker-compose.yml
├── .env
├── .gitignore
├── install_docker.sh
└── README.md

### Архитектура

Проект состоит из 2-х частей:

**app** - основное приложение, показывающее приветственную строку, если все было настроено правильно
**ngixn** - reverse-proxy для сервера, который торчит наружу к миру.

Это stateless приложение с одной единственной командой GET к http серверу.
Сервер запускается от свежесозданного USER без явных root прав.

Nginx контейнер зависит от статуса сервера и без него не запустится.

### Схема взаимодействия

Запрос:
Клиент -> Nginx:80 -> Server:8080

Ответ:
Server:8080 "Code: 200, "Hello .."" -> Nginx:80 -> Клиент

### Использованные технологии

-   Python:3.13 без дополнительных пакетов,
    только голый http.server из стандартной библиотеки
    для серверной обработки
-   Ngixn:Alpine для reverse-proxy к серверу
-   Docker - для контейнирезации и развертки проекта
-   Docker Compose - для запуска множественных контейнеров (app и Nginx в нашем случае)
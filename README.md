# Kittygram в Docker

Скопируйте .env.example в .env и задайте собственный секрет Django, пароль базы, хосты и домены CSRF.
Для локального запуска используйте docker compose up -d --build.
Затем выполните docker compose exec backend python manage.py migrate и docker compose exec backend python manage.py collectstatic --noinput.
Откройте http://localhost:9000.

Для публикации образов задайте секреты GitHub DOCKER_USERNAME и DOCKER_PASSWORD. Для уведомлений задайте TELEGRAM_TOKEN и TELEGRAM_CHAT_ID. Для развёртывания установите переменную DEPLOY_ENABLED=true и задайте секреты HOST, USER и SSH_KEY.
На сервере установите Docker Compose и создайте kittygram/.env с теми же параметрами и DOCKER_USERNAME.
Настройте внешний Nginx и HTTPS для домена, направив запросы на localhost:9000.
Сборка публикует три образа и применяет миграции перед запуском приложения.
Для приватных образов предварительно выполните docker login на сервере.

Серверный деплой и публикация образов требуют действующих доступов. В подготовленном архиве секретов нет.

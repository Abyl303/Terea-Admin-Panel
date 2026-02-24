# Terea Admin Panel

Админ-панель для управления товарами Terea.

Проект позволяет:
- добавлять товары
- удалять товары
- менять доступность товаров
- хранить данные в PostgreSQL

Backend построен на Spring Boot, а приложение контейнеризировано с помощью Docker.

---

# Technologies

- Java 17
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Docker
- Docker Compose
- HTML + JavaScript

---

# Architecture

Admin Panel (HTML + JS)

↓

Spring Boot REST API

↓

PostgreSQL Database

---

# API

## Получить список товаров

GET

---

## Создать товар

POST


Example JSON:

```json
{
  "productName": "Terea",
  "flavor": "Blueberry",
  "price": 1200,
  "quantity": 10,
  "available": true
}

Run project with Docker
1 Clone repository
git clone https://github.com/YOUR_USERNAME/terea-admin-panel.git

2 Go to project directory
cd terea-admin-panel

3 Run containers
docker compose up --build

Docker will start:
-Spring Boot application
-PostgreSQL database

Stop project
docker compose down

Public access via ngrok
Run:
ngrok http 8080

Then open:
https://xxxx.ngrok-free.dev/admin.html

src
 ├ controller
 ├ service
 ├ repository
 ├ model

resources
 ├ static
 │   └ admin.html
 └ application.properties

Dockerfile
docker-compose.yml
pom.xml





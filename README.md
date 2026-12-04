Cloud Final Project

Учебный проект на Flask по дисциплине «Основы облачных технологий», объединяющий автоматические тесты, конфигурацию Terraform, контейнеризацию, манифесты Kubernetes и сквозной CI/CD-пайплайн в GitHub Actions.
Назначение приложения и схема компонентов

Приложение cloud-demo предоставляет HTTP-маршруты /, /health и /version для проверки состояния, работы и версии сервиса в тестовом окружении.

Схема прохождения изменений:
Коммит или Pull Request в GitHub -> GitHub Actions (final-ci.yml) -> job unit-tests (pytest) -> job iac-check (terraform fmt, init, validate) -> job k8s-smoke (кластер kind, сборка образа cloud-demo:final, загрузка в kind, kubectl apply из k8s/, проверка GET /health).

Состав репозитория:

    app.py — Flask-приложение с маршрутами /, /health и /version

    requirements.txt и requirements-dev.txt — зависимости приложения и пакеты для тестов (pytest)

    tests/test_app.py — модульные тесты эндпоинтов

    Dockerfile — сборка Docker-образа на порту 8000

    k8s/deployment.yaml и k8s/service.yaml — манифесты Kubernetes

    infra/ — конфигурация Terraform

    .github/workflows/final-ci.yml — единый CI/CD workflow

Инструкции локального запуска и пример ответа /health

Установка зависимостей и запуск тестов:
pip install -r requirements-dev.txt
python -m pytest -q

Запуск приложения:
python app.py

Пример ответа на GET /health (HTTP 200):
{"status": "ok"}
Описание CI/CD-пайплайна и назначения каждой job

Workflow .github/workflows/final-ci.yml запускается при push, pull_request и workflow_dispatch и включает три job:

    unit-tests — устанавливает зависимости из requirements-dev.txt и запускает pytest

    iac-check — проверяет форматирование, инициализирует конфигурацию без backend и запускает terraform validate в каталоге infra/

    k8s-smoke — запускается только после успешного завершения unit-tests и iac-check, поднимает временный кластер kind, собирает образ cloud-demo:final, загружает его в kind, применяет манифесты из k8s/, ждёт готовности Deployment и проверяет GET /health через port-forward

Описание каталогов k8s/ и infra/ и ограничения учебной конфигурации

Каталог k8s/:

    deployment.yaml — Deployment с именем cloud-demo, 2 репликами, образом cloud-demo:final, политикой imagePullPolicy: IfNotPresent, портом 8000 и readinessProbe по /health

    service.yaml — Service с именем cloud-demo, пробрасывающий порт 80 на порт 8000

Каталог infra/:

    Содержит файлы Terraform (main.tf, variables.tf, outputs.tf, .gitignore и .terraform.lock.hcl) для демонстрации IaC и автоматической проверки в CI.

Ограничения учебной конфигурации:

    Кластер kind создаётся на временном runner GitHub Actions и удаляется после завершения job, поэтому это не постоянный сервер

    В репозитории и отчёте не хранятся terraform.tfstate, папки .terraform/ и generated/, а также секреты, токены и пароли

    Smoke test по /health проверяет базовую доступность сервиса после деплоя, но не заменяет нагрузочные тесты, управление секретами, постоянное хранилище и полноценные стратегии выката и отката в продакшене


Ссылка на успешный запуск workflow: https://github.com/Kubtonk/cloud-final-project/actions/runs/47432228084

Выводы: объединённый workflow final-ci.yml позволяет автоматически проверять код и конфигурацию Terraform до сборки образа и развёртывания в kind, а также подтверждать HTTP-доступность эндпоинта /health после применения манифестов Kubernetes.
Версия приложения

Текущая версия: 1.0.

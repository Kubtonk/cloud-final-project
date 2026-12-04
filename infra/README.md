# Cloud Final Project

Учебный проект по дисциплине Основы облачных технологий, объединяющий Flask-приложение, модульные тесты, конфигурацию Terraform (infra/), манифесты Kubernetes (k8s/) и CI/CD-пайплайн в GitHub Actions.

## Архитектура и компоненты
- app.py  приложение на Flask с маршрутами /, /health и /version.
- tests/test_app.py  модульные тесты на pytest.
- Dockerfile  сборка образа приложения на порту 8000.
- k8s/deployment.yaml и k8s/service.yaml  Deployment cloud-demo (2 реплики, образ cloud-demo:final, imagePullPolicy: IfNotPresent, порт 8000, readinessProbe по /health) и Service (порт 80 -> 8000).
- infra/  конфигурация Terraform (main.tf, variables.tf, outputs.tf, .gitignore, .terraform.lock.hcl).
- .github/workflows/final-ci.yml  workflow с job unit-tests, iac-check и k8s-smoke.

## Локальный запуск и проверка /health
    pip install -r requirements-dev.txt
    python -m pytest -q
    python app.py

Пример ответа GET /health (HTTP 200):
    {"status": "ok"}

## CI/CD-пайплайн
- unit-tests  установка зависимостей и запуск pytest.
- iac-check  проверка форматирования, инициализация без backend и terraform validate.
- k8s-smoke  запускается после unit-tests и iac-check, поднимает кластер kind, собирает cloud-demo:final, загружает образ в kind, применяет манифесты из k8s/ и проверяет GET /health.

## Ограничения учебной конфигурации
- Временный кластер kind на GitHub-hosted runner удаляется после завершения job и не является постоянным сервером.
- Провайдер local в Terraform используется для проверки конфигурации без реальных облачных ресурсов и без хранения terraform.tfstate в репозитории.

## Версия приложения
Текущая версия: 1.0.

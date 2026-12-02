# devops-intern

Учебный проект стажировки DevOps (30.11.2026 – 20.01.2027).
Цель: воспроизводимый процесс доставки приложения: Git → CI/CD → Docker Registry → Kubernetes → мониторинг. Облачная часть описывается OpenTofu (совместим с Terraform).

## Окружение

- Ubuntu 24.04 LTS в WSL2, systemd включён
- Docker Desktop (WSL-интеграция), kubectl, kind, Helm, OpenTofu
- Репозиторий: GitHub (приватный), CI: GitHub Actions

## Структура

    app/          исходники приложения (frontend, api, db)
    scripts/      вспомогательные Bash-скрипты
    infra/        nginx, compose, kubernetes/helm, terraform, monitoring
    docs/         документация этапов, схемы, runbook'и
    .github/      workflows CI/CD

## Этапы

| Этап | Тема | Статус |
|---|---|---|
| 01 | Linux и Git | в работе |
| 02 | Networking | - |
| 03 | Docker | - |
| 04 | CI/CD | - |
| 05 | Kubernetes и Helm | - |
| 06 | Terraform / OpenTofu | - |
| 07 | Observability | - |

Подробности по каждому этапу: docs/stages/.

## Запуск

Добавляется по мере выполнения этапов.

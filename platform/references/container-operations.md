---
id: "REF-container-operations"
description: "Подбор проектных навыков для OrbStack, Docker и Kubernetes."
kind: "reference"
status: "current"
owner: "maintainer"
related: ["skills-installation.md"]
---

# Выбор навыков для контейнеров и Kubernetes

Локальная среда и способ выпуска выбираются независимо. Например, разработчик может собирать образ в OrbStack и выпускать его в удалённый кластер через GitOps.

| Когда подключать | Навыки и источник |
|---|---|
| OrbStack на macOS | Проверка состояния среды и Docker context через [orbstack](https://github.com/kwanpham2195/agent-stuff/tree/main/skills/orbstack). |
| Dockerfile, сборка образа, Compose | Выбрать docker-build-strategies или docker-compose-patterns из [Docker Skills](https://github.com/docker/skills) по задаче. |
| Подготовка ресурсов и доставка в Kubernetes | k8s-manifest-generator, helm-chart-scaffolding или gitops-workflow из [kubernetes-operations](https://github.com/wshobson/agents/tree/main/plugins/kubernetes-operations). |
| Диагностика кластера | Начать с k8s-triage из [k8s-skills](https://github.com/k8s-servant/k8s-skills), затем подключить профильный навык по симптому. Диагностика использует операции чтения. |

Для контейнерного профиля предложите [go-container-operations](../skills/go-container-operations/SKILL.md) из снимка платформы и нужные строки таблицы. Сверьте имя в SKILL.md выбранной ревизии. По [порядку установки](skills-installation.md) подключите согласованные общие навыки глобально. Запишите имя, источник и ожидаемый SHA в engineering.yaml и проверьте обнаружение выбранной ADE.

В MANUAL.md продукта для каждой среды укажите Docker context, registry, Kubernetes context и namespace (где применимо), расположение манифестов, chart или GitOps-репозитория, команды проверки релиза и отката. Указывайте имена подключений без содержимого kubeconfig и токенов.

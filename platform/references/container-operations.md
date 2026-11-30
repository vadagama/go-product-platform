---
id: "REF-container-operations"
description: "Навыки для OrbStack и Docker, установка Radar и MCP для Kubernetes."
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

## Radar для Kubernetes

Включайте [Radar](https://github.com/skyhook-io/radar) и его встроенный MCP в план, если продукт предполагает работу с локальным или серверным кластером (`deployment.kubernetes_access: local | remote | both`). Это относится и к разработке в локальном кластере при выпуске на VM. Для старого профиля с `deployment.target: kubernetes` уточните доступ к кластеру. `none` означает, что работа с кластером не предусмотрена, а `null` — что выбор ещё не зафиксирован.

1. Установите CLI на рабочую машину. На macOS используйте `brew install kubectl-radar` или бинарник из [официального релиза](https://github.com/skyhook-io/radar/releases/latest), сверив SHA256 с `checksums.txt`. Для других систем см. [варианты установки](https://github.com/skyhook-io/radar#installation). Проверьте `kubectl-radar --version` или `radar --version`, в зависимости от имени бинарника.
2. Для локального или удалённого API запускайте Radar на рабочей машине с kubeconfig для нужного кластера. Перед запуском проверьте `kubectl --kubeconfig "$radar_kubeconfig" config current-context` и права чтения в нужном namespace. Для удалённого API используйте уже настроенный доступ, например VPN. Для общего экземпляра используйте [установку через Helm](https://github.com/skyhook-io/radar/blob/main/docs/in-cluster.md). При удалённом подключении MCP используйте HTTPS и [OIDC с правами Kubernetes пользователя](https://github.com/skyhook-io/radar/blob/main/docs/mcp.md#remote-authentication-with-oidc).
3. Для локального запуска используйте `kubectl-radar --kubeconfig "$radar_kubeconfig" --namespace "$ns" --listen-address 127.0.0.1 --port 9280 --no-browser --mcp-read-only`. Режим `--mcp-read-only` ограничивает MCP. Для ограничения доступа UI применяйте права Kubernetes пользователя из kubeconfig. Передавайте namespace явно при запросах MCP к ресурсам в конкретном namespace.
4. Зарегистрируйте URL с путём `/mcp-readonly` в пользовательских настройках выбранного агента. Для локального экземпляра в Codex используйте `codex mcp add radar --url http://127.0.0.1:9280/mcp-readonly`, в Claude Code — `claude mcp add --scope user --transport http radar http://127.0.0.1:9280/mcp-readonly`. Для других клиентов используйте [справочник Radar MCP](https://github.com/skyhook-io/radar/blob/main/docs/mcp.md#setup-instructions). Если запись уже есть, сначала сверьте URL. Radar должен работать во время вызовов MCP.
5. Проверьте обнаружение MCP в выбранном клиенте и выполните запрос чтения ресурса в нужном namespace. Если кластер ещё недоступен, для проверки транспорта и списка инструментов запустите `kubectl-radar --mcp-catalog-only --no-browser --mcp-read-only`. Отметьте, что чтение из кластера ожидает проверки. Запишите в MANUAL.md версию, способ запуска, URL MCP, context, namespace и результат проверки.

Для первичной диагностики используйте глобальный `k8s-triage` из таблицы выше и профильные навыки по симптомам. Переиспользуйте установленные копии после сверки источника и ревизии. Radar передаёт агенту подсказки через MCP. Навыки из `.agents/skills` репозитория Radar предназначены для разработки самого Radar.

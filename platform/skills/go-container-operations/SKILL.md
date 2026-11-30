---
name: go-container-operations
description: Подготовка образов Docker, проверка OrbStack, выпуск Go-продукта в Kubernetes через kubectl и диагностика rollout. Использовать при сборке контейнера, деплое или сбое в кластере.
---

# Контейнеры и выпуск в Kubernetes

Прочитайте deployment в engineering.yaml и порядок выпуска в MANUAL.md продукта. Если среда неизвестна, уточните цель операции. Для выбора инструментов используйте [справочник эксплуатации](../../references/container-operations.md).

1. На macOS с выбранным OrbStack проверьте `orb status`, затем `docker context show` и `docker info`. При недоступном движке сначала восстановите локальную среду. Для другого runtime начните с Docker CLI.
2. Соберите образ по Dockerfile продукта, проверьте запуск и health endpoint. Для удалённого кластера используйте доступный ему registry и запишите digest опубликованного образа в описание релиза.
3. Перед обращением к Kubernetes сверьте окружение, context, namespace и имя workload с MANUAL.md. Передавайте context и namespace явно в каждой команде. Сначала проверьте доступ командой `kubectl --context "$ctx" -n "$ns" auth can-i get deployments`.
4. Для прямого выпуска проверьте, что манифесты относятся к выбранной среде. Выполните `kubectl --context "$ctx" -n "$ns" diff -f "$manifests"` (код 1 означает наличие различий, выше 1 — ошибку). После согласования выпуска примените тот же набор через `kubectl --context "$ctx" -n "$ns" apply -f "$manifests"`. Для Helm используйте release и values из MANUAL.md, для GitOps внесите изменение в репозиторий среды и дождитесь синхронизации контроллера.
5. Для Deployment проверьте `kubectl --context "$ctx" -n "$ns" rollout status deployment/"$workload" --timeout=5m` и health endpoint. При сбое проверьте состояние Pod, события и логи нужного контейнера через get, describe и logs. Зафиксируйте причину и результат в журнале выпуска. Для отката восстановите предыдущую ревизию тем же способом доставки и повторите проверку.

Если для выбранного кластера настроен Radar, используйте его MCP в режиме чтения для проверки состояния workload, событий и логов. Перед запросами сверьте активный context Radar и namespace с MANUAL.md. При недоступности MCP используйте команды `kubectl` из шагов выше.

---
id: "REF-platform-materials"
description: "Карта материалов платформы: навыки, шаблоны, handbook, справочники установки, constitution и правила приоритета проектного набора. Читать, чтобы найти нужный документ платформы."
kind: "reference"
status: "current"
owner: "maintainer"
related: ["../README.md"]
---

# Go Product Platform — материалы платформы

Материалы платформы — md- и yaml-документы, связанные гиперссылками; в наборах
проектов допускаются и исполняемые скрипты. Настройку и сопровождение выполняет
агент по документам, подтверждая план у пользователя: вручную настраивать проект
в консоли не требуется. Состав набора продукта фиксирует `engineering.yaml`
в корне продукта.

Дополнительные интеграции продукта — [Supabase Cloud, вход через Telegram и чат-боты](references/supabase-telegram.md).

| Путь | Описание |
|---|---|
| `skills/go-platform-bootstrap/` | Навык начальной настройки: SKILL.md (профили, установка, инициализация, критерии готовности) + references (опросник, источники навыков, операции агента, примеры AGENTS.md/CLAUDE.md) |
| [go-product-reverse](skills/go-product-reverse/SKILL.md) | Восстановление графа, архитектуры, контрактов и документации по исходникам продукта |
| `skills/go-product-modernization/` | Аудит готового Git-продукта, рефакторинг/миграция стека, этапы и завершение перехода; [навык](skills/go-product-modernization/SKILL.md) |
| `skills/go-project-platform-manager/` | Глобальный управляющий навык: порядок установки, выбора и обновления набора через агента |
| `templates/` | Шаблоны init-документов и таблица соответствия артефактов навыкам; состав и границы — [templates/README.md](templates/README.md) |
| `handbook/` | Руководство — канонический Markdown-источник |
| `references/` | Инструкции установки: [platform-installation.md](references/platform-installation.md), [skills-installation.md](references/skills-installation.md), [canvas-installation.md](references/canvas-installation.md), [codebase-memory-installation.md](references/codebase-memory-installation.md), [UI](references/prototyping-installation.md), [модели](references/model-harness-configuration.md), [ADE](references/ade-installation.md) |
| `constitution.md` | Инженерные инварианты проекта |

Глобальные каталоги `~/.agents/skills/` и `~/.claude/skills/` служат источниками.
Общие навыки подключайте из глобальной установки по имени и ревизии в engineering.yaml. В Git продукта храните собственные навыки и настройки.

**Попросите агента:** «Покажи активные навыки этого проекта и предложи обновления, но ничего не устанавливай без моего подтверждения». Агент должен прочитать `AGENTS.md`, затем `~/.agents/skills/go-project-platform-manager/SKILL.md`.

Ни настройка продукта, ни работа в worktree сами по себе не разрешают установку,
обновление или сканирование глобальных навыков. Пользователь одобряет глобальные
изменения отдельно.

## Целевой UI и эксперименты

[Общий UI-набор](references/prototyping-installation.md) с Impeccable
используется для целевого приложения и прототипов. Режимы: `skills`, `canvas`,
`none`, `both`; эксперименты включаются отдельно. Документация целевого UI —
`docs/ui/DESIGN.md` и `docs/ui/SPEC-NNNN-name/{vision,components,screens}.md`.

Прототипы проверяют идеи на едином согласованном стеке в отдельных каталогах
`prototypes/PROTOTYPE-0001-name`, `prototypes/PROTOTYPE-0002-name`. В продукт переносятся проверенные
решения; код оценивается отдельно. Существующий `prototype/` мигрируется после
проверки назначения приложения, без автоматического перемещения.

## Среды разработки и модели

При настройке пользователь выбирает одну или несколько ADE и основную среду:
Codex, Claude Code, OpenCode, Orca, Zed. Опции и множественный выбор показываются
нативными формами, когда они доступны; ограничения интерфейса учитывает агент.
Настраиваются только выбранные интеграции, предпочтения можно изменить позже.

Затем выбираются модели и исполнители для документации, кода, UI, ревью кода,
ревью дизайна, требований и архитектуры. Назначения фиксируются в engineering.yaml;
управляющий навык умеет [перенастроить существующий продукт](references/model-harness-configuration.md).
[Единая инструкция ADE](references/ade-installation.md) описывает установку,
адаптеры и проверку всех пяти сред. Для Orca и Zed отдельно выбирается запускаемый
агент. Для каждой роли проверяются провайдер, точный model ID и
способ запуска. Claude, DeepSeek и GLM доступны через совместимые назначения,
подтверждённые в выбранной среде.

Для React/Vite и Wails доступен [Storybook 11.0.2 с инструментами разработки агентами](references/prototyping-installation.md#storybook-agents). Для редактирования темы доступен tweakcn, для таблиц, канбан-досок и составных экранов — ReUI с официальным навыком и MCP. [Настройка UI-инструментов](references/prototyping-installation.md#react-ui-tools).

Для целевого UI платформа задаёт версионирование общей дизайн-системы, поиск компонентов в Storybook и блокирующие проверки в CI. [Контракт дизайн-системы](handbook/03-platforms-ui.md#ui-pipeline).

Для React web/webview доступна [дизайн-система Small на shadcn/ui и Base UI](references/prototyping-installation.md#опция-small-ui). Выбор хранится в `engineering.yaml → ui.design_system`: `small` включает профиль, `null` или отсутствие поля сохраняет обычную настройку.

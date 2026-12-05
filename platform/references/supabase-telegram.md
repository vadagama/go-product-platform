---
id: "REF-supabase-telegram"
description: "Настройка Supabase Cloud, входа через Telegram OIDC и Telegram-ботов для Go-продукта."
kind: "reference"
status: "current"
owner: "maintainer"
related: ["../templates/engineering.yaml", "../handbook/07-security-identity.md"]
---

# Supabase Cloud и Telegram для Go-продукта

В инженерном профиле продукта выберите сервисы и каналы независимо. Например, для кабинета и одного служебного бота:

```yaml
integrations:
  supabase_cloud: ["database", "auth", "storage"]
  telegram_login: "supabase-auth"
  telegram_bots:
    - id: "staff"
      delivery: "webhook"
```

Пустой список подключает ноль сервисов или ботов. Отсутствующие поля старого профиля и null для входа означают, что опция ещё не выбрана. Идентификатор бота уникален в продукте. Ссылки на окружения и имена секретов храните в MANUAL.md. Значения секретов передавайте через окружение или хранилище секретов.

## Управляемые сервисы Supabase

1. Выберите проект и регион для каждого окружения и перечислите нужные возможности: PostgreSQL (`database`), Auth (`auth`), Storage (`storage`), Realtime (`realtime`) или Edge Functions (`edge-functions`). Размещение Go API определяется отдельно полем `deployment.target`. Доменные команды и проверка прав остаются в Go. Edge Functions выбирайте по необходимости, например для существующего адаптера.
2. Для Go API с pgx возьмите строку соединения из панели Connect. Для долгоживущего сервера используйте прямое TLS-соединение или session pooler с учётом сетевой доступности. Задайте лимит пула. Выберите один инструмент миграций и проверьте их с чистой базой и с предыдущей версией схемы. [Подключение к PostgreSQL](https://supabase.com/docs/guides/database/connecting-to-postgres)
3. Если клиент использует Data API, задайте явные права и RLS для открытых таблиц. Для Storage определите доступ к bucket и объектам, для закрытых вложений ограничьте срок подписанной ссылки. В публичном клиенте допустим publishable key. Секретные ключи и legacy service_role держите на сервере. [Защита Data API](https://supabase.com/docs/guides/api/securing-your-api)
4. Проверьте выбранные сервисы в тестовом окружении: запрос из Go под прикладной ролью, вход с проверкой JWT, загрузку своего вложения и отказ в чтении чужого. Для Realtime проверьте доставку события нужному подписчику, для Edge Functions — вызов с требуемыми правами. Запишите фактические результаты и порядок восстановления данных в MANUAL.md.

## Вход через Telegram

Для варианта `supabase-auth` включите `auth` в списке облачных сервисов. Создайте в Supabase Auth custom OIDC provider с идентификатором `custom:telegram`, issuer `https://oauth.telegram.org` и scopes `openid profile`. Включите возможность входа без email. В BotFather зарегистрируйте точный callback URL провайдера из Dashboard и получите OIDC client ID и secret. В Supabase разрешите адрес возврата приложения. Инициируйте вход через `signInWithOAuth` с этим идентификатором и PKCE; завершайте обмен кода на том же origin, где хранится verifier. Go API проверяет подпись access token Supabase, issuer, audience и срок действия. [Custom OIDC в Supabase](https://supabase.com/docs/guides/auth/custom-oauth-providers)

Для варианта `direct-oidc` Go использует Telegram Authorization Code Flow с PKCE, одноразовыми state и nonce. Зарегистрируйте callback приложения в BotFather, обменяйте код на сервере, проверьте ID token по JWKS, issuer, audience, сроку действия и nonce и выдайте сессию продукта. В обоих вариантах свяжите проверенную внешнюю идентичность с внутренним пользователем. Связь с пользователем Bot API устанавливайте по подтверждённым идентификаторам; совпадения username, телефона или похожих значений sub недостаточно. Действующие роли проверяет сервер. Проверьте успешный вход, отказ при неверном или повторном callback и потерю доступа после отзыва роли. [Telegram Login](https://core.telegram.org/bots/telegram-login)

## Чат-боты через Telegram Bot API

Создайте бота в BotFather и передайте токен Go-адаптеру. Опишите команды, кнопки, возврат и обработку устаревших действий. Для разных аудиторий можно завести отдельных ботов с собственными токенами и состоянием диалога. Для обработчика используйте два альтернативных режима доставки:

- `polling` — один получатель вызывает getUpdates и продвигает offset после надёжной записи обновления. Перед переходом с webhook снимите его через deleteWebhook.
- `webhook` — зарегистрируйте HTTPS URL через setWebhook с отдельным secret_token для каждого бота. Входящий обработчик проверяет заголовок X-Telegram-Bot-Api-Secret-Token до записи и обработки. Подтверждайте доставку после надёжного сохранения обновления.

В обоих режимах защищайте доменные команды от повторной доставки по паре (bot_id, update_id). Для callback-кнопок отвечайте через answerCallbackQuery и проверяйте полномочия отправителя на запрошенное действие. Для приёмки пройдите /start и одно действие с кнопки на тестовом боте, повторите update и проверьте один доменный эффект. Для webhook проверьте отказ при неверном секрете, для двух ботов — независимость диалогов и одинаковых update_id. [Telegram Bot API](https://core.telegram.org/bots/api)

Для агентной разработки используйте навыки supabase и supabase-postgres-best-practices по задачам данных и Auth, telegram-bot-ui — для сообщений, клавиатур и сценариев диалога. [Каталог платформы](../skills/go-platform-bootstrap/references/skill-sources.md)

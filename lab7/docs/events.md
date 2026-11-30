# События TimeCapsule

Все события публикуются в тему SNS `timecapsule-dev-events` (`eu-central-1`). Тело сообщения — JSON. Подписки фильтруют события по атрибуту сообщения `event_type` или по телу сообщения.

| Событие | Кто публикует | Подписчики |
| --- | --- | --- |
| `capsule.sealed` | Сервер приложения (`App\Services\EventPublisher`) после сохранения капсулы | Очередь `timecapsule-dev-mail` → Lambda `timecapsule-dev-mailer` |
| Запись о вызове `timecapsule-dev-opener` | Служба Lambda через назначение (on-success destination) после каждого успешного вызова | Почта (фильтр: открылась хотя бы одна капсула) |

## `capsule.sealed`

Атрибут сообщения `event_type = capsule.sealed` (String). Подписка очереди использует `Raw message delivery`, поэтому в очередь попадает тело без оболочки SNS.

```json
{
  "type": "capsule.sealed",
  "event_id": "4f1c2a7e-9b1d-4c55-8e0a-2f6b3c9d1a20",
  "occurred_at": "2026-11-28T09:15:02Z",
  "capsule_id": 6,
  "user_id": 3,
  "title": "LR7 after (SNS)",
  "recipient": "lab-tester@example.com",
  "open_at": "2027-01-01T10:00:00Z"
}
```

| Поле | Зачем получателю |
| --- | --- |
| `type`, `event_id`, `occurred_at` | Различать типы событий, находить конкретное событие в журналах, понимать, когда оно случилось. |
| `capsule_id`, `user_id` | Записать уведомление нужному владельцу и не создать второе для той же капсулы (ключ идемпотентности `capsule_id` + вид уведомления). |
| `title`, `recipient`, `open_at` | Текст и адрес письма без лишнего запроса к базе. |

Не передаются: текст капсулы (`message`), имя файла и путь вложения в S3, хеш пароля, cookie и сессия. Письму они не нужны, а всё, что попадает в тему, видят все её подписчики и журналы. Получатель, которому понадобятся данные, читает их из базы по `capsule_id`.

## Открытие капсул (запись о вызове Lambda)

`timecapsule-dev-opener` раз в минуту вызывается EventBridge Scheduler асинхронно. Функция ничего не публикует сама — она возвращает список открытых капсул, а служба Lambda отправляет в тему запись о вызове. У записи нет атрибутов сообщения, поэтому почтовая подписка фильтрует тело (`FilterPolicyScope = MessageBody`): письмо приходит, только если `responsePayload.count > 0`.

```json
{
  "version": "1.0",
  "timestamp": "2026-11-28T09:31:00.512Z",
  "requestContext": {
    "requestId": "c3b5...",
    "functionArn": "arn:aws:lambda:eu-central-1:<account-id>:function:timecapsule-dev-opener:$LATEST",
    "condition": "Success",
    "approximateInvokeCount": 1
  },
  "requestPayload": { "...": "событие Scheduler" },
  "responseContext": { "statusCode": 200, "executedVersion": "$LATEST" },
  "responsePayload": {
    "type": "capsule.opened",
    "count": 1,
    "capsules": [
      { "capsule_id": 7, "title": "LR7 opens soon", "open_at": "2026-11-28T09:30:00Z" }
    ]
  }
}
```

Политика фильтра почтовой подписки:

```json
{ "responsePayload": { "count": [ { "numeric": [ ">", 0 ] } ] } }
```

Очередь писем подписана с фильтром по атрибуту `event_type = capsule.sealed`, поэтому записи о вызовах в неё не попадают. Уведомление «капсула открыта» в таблицу `notifications` пишет сам opener в той же транзакции, что и открытие.

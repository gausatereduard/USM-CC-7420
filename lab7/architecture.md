# TimeCapsule — схема после ЛР7

Медленная и фоновая работа вынесена из веб-запросов в Lambda-функции. Остальное как после ЛР6.

```mermaid
flowchart LR
    U["Браузер"] -->|HTTP| ALB["Application Load Balancer"]
    ALB --> APP["timecapsule-dev-asg · Laravel · app-sg"]
    APP -->|"capsule.sealed · sns:Publish через роль EC2"| T(["SNS · timecapsule-dev-events"])
    APP -->|сессии| DDB["DynamoDB · timecapsule-dev-sessions"]
    APP -->|TCP 5432, TLS| DB[("RDS PostgreSQL · private-a")]
    T -->|"raw · event_type = capsule.sealed"| Q["SQS · timecapsule-dev-mail · видимость 180 с"]
    Q -. "после 3 получений" .-> DLQ["SQS · timecapsule-dev-mail-dlq · 14 дней"]
    Q -->|"служба Lambda опрашивает · пачка 5 · concurrency 2"| M["Lambda · timecapsule-dev-mailer · VPC, lambda-sg"]
    M -->|"notifications · ON CONFLICT DO NOTHING"| DB
    S["EventBridge Scheduler · rate(1 minute)"] -->|асинхронный вызов| O["Lambda · timecapsule-dev-opener · VPC, lambda-sg"]
    O -->|"UPDATE capsules · notifications"| DB
    O -. "запись о вызове · on-success destination" .-> T
    T -->|"responsePayload.count > 0"| E["edgaussed@gmail.com"]
    SCH2["Scheduler 23:00 (ЛР5)"] -->|StopDBInstance| DB
```

Lambda-функции работают в приватных подсетях без выхода в интернет: сообщения из SQS забирает и записи о вызовах публикует служба Lambda, а не код функций.

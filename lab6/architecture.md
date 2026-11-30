# TimeCapsule — схема после ЛР6

Серверы приложения стали взаимозаменяемыми: их запускает группа Auto Scaling из одного образа, пользователи приходят через Application Load Balancer, сессии лежат в DynamoDB. `app-server` с Elastic IP больше не используется.

```mermaid
flowchart LR
    Browser[Браузер]
    Admin[Администратор]
    subgraph AWS["AWS · eu-central-1"]
        S3["Приватный S3 · uploads/"]
        Sessions["DynamoDB · timecapsule-dev-sessions · TTL expires_at"]
        Scheduler["EventBridge Scheduler · 23:00 Europe/Chisinau"]
        DNS["Приватная зона Route 53 · db.timecapsule.internal"]
        subgraph VPC["timecapsule-dev-vpc"]
            ALB["Application Load Balancer · public-a + public-b · alb-sg: HTTP 80 отовсюду"]
            subgraph ASG["timecapsule-dev-asg · 2–4 t3.micro · target tracking 50 запросов/мин на сервер"]
                subgraph A["eu-central-1a · public-a"]
                    AppA["Laravel · app-sg"]
                    DB["private-a · timecapsule-dev-rds · PostgreSQL 16 · Single-AZ"]
                end
                subgraph B["eu-central-1b · public-b"]
                    AppB["Laravel · app-sg"]
                    Bastion["bastion"]
                end
            end
        end
    end
    Browser -->|HTTP по DNS-имени ALB| ALB
    ALB -->|HTTP 80, только от alb-sg · проверка /health| AppA
    ALB --> AppB
    Admin -->|SSH| Bastion
    Bastion -->|SSH| AppA
    AppA -->|DNS-запрос| DNS
    DNS -.->|CNAME на endpoint| DB
    AppA -->|TCP 5432 с TLS, от app-sg| DB
    AppB -->|TCP 5432 с TLS| DB
    AppA -->|Get/Put/Update/DeleteItem через IAM-роль| Sessions
    AppB --> Sessions
    AppA -->|HTTPS через IAM-роль| S3
    Scheduler -->|StopDBInstance| DB
```

Bastion находится в `public-b` вне группы; на схеме он рядом с её сервером только для компактности.

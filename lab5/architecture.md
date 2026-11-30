# TimeCapsule — схема после ЛР5

Действующая архитектура после переноса базы в RDS. Старый `db-server` удалён.

```mermaid
flowchart LR
    Browser[Браузер]
    Admin[Администратор]
    subgraph AWS["AWS · eu-central-1"]
        S3["Приватный S3 · uploads/"]
        Scheduler["EventBridge Scheduler · 23:00 Europe/Chisinau"]
        DNS["Приватная зона Route 53 · db.timecapsule.internal"]
        subgraph VPC["timecapsule-dev-vpc"]
            subgraph A["eu-central-1a"]
                App["public-a · timecapsule-dev-web · Laravel · web-sg"]
                DB["private-a · timecapsule-dev-rds · PostgreSQL 16 · Single-AZ"]
            end
            subgraph B["eu-central-1b"]
                Bastion["public-b · bastion"]
                Subnet["private-b · в группе подсетей RDS, без standby"]
            end
        end
    end
    Browser -->|HTTP через Elastic IP| App
    Admin -->|SSH| Bastion
    Bastion -->|SSH ProxyJump| App
    App -->|DNS-запрос| DNS
    DNS -.->|CNAME на endpoint| DB
    App -->|TCP 5432 с TLS, только от web-sg| DB
    Scheduler -->|StopDBInstance через отдельную IAM-роль| DB
    App -->|HTTPS · запись и удаление через IAM-роль EC2| S3
    Browser -->|HTTPS GET по подписанной ссылке| S3
```

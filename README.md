
## 3.2 Technischer Kontext

Der OnboardingBuddy besteht aus einem React-Frontend und
einem Spring-Boot-Backend. Die Kommunikation erfolgt über
eine REST-API mittels HTTPS.

```mermaid
flowchart LR
    U[Benutzer] --> FE[React Frontend]
    FE -->|HTTPS / REST| BE[Spring Boot Backend]
    BE --> DB[(PostgreSQL)]
    BE --> HNU[HNU-Authentifizierungsdienst]
```

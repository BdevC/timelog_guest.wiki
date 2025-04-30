Guest Service
```mermaid
---
title: Guest service
---
stateDiagram-v2
    Land: Landing Page
    Auth: Authorization
    Reg: Registration
    [*] --> Land
    Land --> Auth
    Land --> Reg
    Reg --> Auth
    Auth --> [*] : To Dashboard
```


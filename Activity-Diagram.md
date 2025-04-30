Guest Service
```mermaid
---
title: Guest service
---
stateDiagram-v2
    state GuestService {
       Land: Landing Page
       Auth: Authorization
       Reg: Registration
       [*] --> Land
       Land --> Auth
       Land --> Reg
       Reg --> Auth
       Auth --> [*]: To Dashboard
    }
```


```mermaid
---
title: Dashboard
---
stateDiagram-v2
    Log: Log Book
    Edit: Edit(Add/Delete)
    Viz: Visualization

    state DatabaseService {
        Database
    }

    state Dashboardservice {
        [*] --> Dashboard: From Landing
        Dashboard --> Log
        Log --> Edit
        Log --> Viz
    }
    

    
```

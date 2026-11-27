```mermaid
usecaseDiagram
    actor "Volunteer" as VOL
    actor "Emergency Coordinator" as EC

    package "Sahayak Mesh System" {
        usecase "Login" as UC_Login
        usecase "Submit Disaster Report" as UC_SubmitReport
        usecase "Record Voice Report" as UC_VoiceReport
        usecase "Submit Text Report" as UC_TextReport
        usecase "Receive Resource Updates" as UC_ReceiveUpdates
        usecase "View Report Status" as UC_ViewStatus

        usecase "View Incoming Reports" as UC_IncomingReports
        usecase "Monitor Available Resources" as UC_MonitorResources
        usecase "Review AI Recommendations" as UC_ReviewAI
        usecase "Approve Resource Allocation" as UC_ApproveAlloc
        usecase "Dispatch Resources" as UC_Dispatch
        usecase "Monitor Disaster Dashboard" as UC_Dashboard
    }

    VOL --> UC_Login
    VOL --> UC_SubmitReport
    VOL --> UC_VoiceReport
    VOL --> UC_TextReport
    VOL --> UC_ReceiveUpdates
    VOL --> UC_ViewStatus

    EC --> UC_Login
    EC --> UC_IncomingReports
    EC --> UC_MonitorResources
    EC --> UC_ReviewAI
    EC --> UC_ApproveAlloc
    EC --> UC_Dispatch
    EC --> UC_Dashboard

    UC_SubmitReport ..> UC_VoiceReport : <<include>>
    UC_SubmitReport ..> UC_TextReport : <<include>>
    UC_ApproveAlloc ..> UC_Dispatch : <<include>>
    UC_ReviewAI ..> UC_MonitorResources : <<include>>
```

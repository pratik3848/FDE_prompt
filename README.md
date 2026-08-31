## Architecture

```mermaid
flowchart TB
    Chat["Customer Web / Mobile Chat"] --> Messaging["Service Cloud Messaging"]
    Messaging --> Atlas["Agentforce + Atlas Reasoning Engine"]
    Atlas --> Master["Master Agent"]

    Master --> Order["Order Status Agent"]
    Master --> Account["Account Agent"]
    Master --> Policy["Policy Agent — Phase 2"]

    Order --> OrderSystems["Order and Shipment Systems — Snowflake, Carrier API"]
    Account --> AccountSystems["Customer and Case Systems — Snowflake, Case Management"]
    Policy --> Knowledge["Approved Policy Knowledge — RAG / Vector Database"]

    OrderSystems --> Decision["Respond or Escalate"]
    AccountSystems --> Decision
    Knowledge --> Decision

    Decision --> Answer["Answer in Chat"]
    Decision --> Handoff["Human Handoff"]
```

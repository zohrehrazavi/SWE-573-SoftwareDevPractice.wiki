# UML Diagrams - System Overview

This page contains the **UML diagrams** for the Exploratory Environment project.  
Each diagram represents a different aspect of the system.

---

## **Use Case Diagram - User Interactions**
This diagram shows how users interact with the system.

```plantuml
@startuml
left to right direction

actor "User" as U
actor "AI System" as AI

rectangle "Exploratory Environment" {
    U -- (Create Research Space)
    U -- (Add Content)
    U -- (Connect Information)
    U -- (Collaborate with Others)
    U -- (Search & Explore Content)
    AI -- (Suggest Relationships)
    AI -- (Summarize Content)
}

@enduml
```
![](https://uml.planttext.com/plantuml/png/NP1DRi8m48NtFiLJ5XLTS0SYn28hf4Ovm90CiIN_HEE15ghUlKuGKi3Bv-_fU_OkAubUWZUUpmfD43TQnU24UtKf6aEz9a7LPPOAbD4zaxf1UylAOOdhnfYvGt7qZEhmC_aaLC0R3l7g9CN0KIly6fJJORl5PYzColZYp2IzHJjHpvyhe1u6x5FKqbp79Of5XIQUamIQTxvUUq-dsSxuTcfnLCkIrqZx47xWiPDVBULb2tGPHyvQzld5aQsRyXiH0ecxh_f_nkmu3lEN_WC0)

## **User Flow Diagram**
This diagram shows the **step-by-step process** a user follows.

```plantuml
@startuml
start
:User logs in;
:User creates a new research space;
:User adds content (text, images, links);
:User connects pieces of information;
:User explores existing research;
:AI suggests relationships;
:User collaborates with others;
:Research project is saved;
stop
@enduml
```
![](https://uml.planttext.com/plantuml/png/HP0nZi9G34JxdC8bAt42QDYI5ea3c1-J67xiBzi1Ze-9bcndo-DvepbueCKyrMuPkjtPoQ3guC2o_rkB4GOv80WzmSW9hOpW3GjzDTZt3aKbI08sGQ_O0ayua6-XijpzPtLJ4IhXq9XAkkerKLUr2ODrPTAhLKrK3kp1CgpSLFmUmUSXlTF5g2wFFdBpVqQjU55ROZyvHj0OoJxtqpT-Cxrb3c07nmVr-wn0MtSWwJzzl040)
## **High-Level System Architecture Diagram**
This diagram represents the **main system components** and their interactions.

```plantuml
@startuml
node "User Interface" {
    [Web App]
    [Mobile App]
}

node "Backend Services" {
    [Content Management]
    [Collaboration Module]
    [AI Processing]
}

node "Database" {
    [User Data]
    [Content Storage]
    [Relationship Mapping]
}

node "External API Integrations" {
    [DeepSeek AI]
    [External Research Databases]
}

[Web App] --> [Backend Services]
[Mobile App] --> [Backend Services]
[Backend Services] --> [Database]
[Backend Services] --> [External API Integrations]

@enduml
```
![](https://uml.planttext.com/plantuml/png/TL7BRi8m4BpxArRS-GL4MZZa40aHLJqW7pR942oCRTccgbJrtp5v0QtYaxqxEu_rEaJsyNhHmjW6jFW8y9IR27_a6Wlw4PJEuHCLPSx9_bNOIcdqXLynJBvnVOPfg8J_KZN2DFjk4vs9LB3X5fTqbMD3QwwivwYieS8sLusXbUMqypQn16NQ9v4DHwuuF8nrVkzL-IfMniJRZdHxw4uad9HBFfnxPTr-fxo6DMMxl0lVzfuU6JQ0Au4pPVb0ESti4S2-Fj7eBNJCqyfekLpHuUzsf7ZUuYpcNwb7ZbBpYDb8KeXrmjz__0O0)

## **Sequence Diagram**
This diagram describes how **users, the system, and AI interact over time**.

```plantuml
@startuml
participant "User" as U
participant "Web App" as WA
participant "Backend" as BE
participant "Database" as DB
participant "AI System" as AI

U -> WA : Create Research Space
WA -> BE : Save New Research Space
BE -> DB : Store Research Space

U -> WA : Add Content
WA -> BE : Send Content
BE -> DB : Store Content

U -> WA : Connect Information
WA -> BE : Process Relationship
BE -> AI : Suggest Connections
AI --> BE : Provide Suggestions
BE --> WA : Show Suggested Connections

@enduml
```
![](https://uml.planttext.com/plantuml/png/PP71RiCW38RlF8NLUrzWXwdGz93BD2sAUdQ9rqHh087RQczV1vKfh2SaVxy_RDWbniZN-QA2d9ET0Zg6JPyeRW0Jz7NzI2VG8MHqr3KpQ7_83PcPGyqQP3nXeWmRKqFTGlURcEPCTQjK3zjtySCRx2CX4tnH8ensX2wW9IL80kOWWGvl11zq_nyHA976B17syKMnkaCF0-ozOt9ScMMPl_gBhe3rhDuviWoj-_PnHfwyM_i-exUKaWnooIoDKtXwvGN4UpsVAN7HB0abOBlglqq3bLpcItkvlXlzlK0QAetQoIxB9py0)

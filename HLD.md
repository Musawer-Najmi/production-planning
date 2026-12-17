# High-level design: production planning

A generic design for turning open sales into manufacturing orders.

## Generic pattern

```mermaid
flowchart LR
  A["Open sales orders"] --> B["Check stock and existing production"] --> C["Suggest plan"] --> D["Person approves"] --> E["Create in ERP"] --> F["Verify and report"]
```

## System context

```mermaid
flowchart LR
  Shop["Shopify"] --> Plan["Planning workflow"]
  Plan <--> ERP["Odoo"]
  Plan <--> Store["Saved plans"]
  Plan <--> TG["Telegram approval"]
  Shop --> Report["Status report workflow"]
  ERP --> Report --> TG
```

## Flow 1: suggestion

```mermaid
flowchart TD
  A["Schedule or request"] --> B["Load open orders, products, production orders"]
  B --> C{"Eligible and not yet planned?"}
  C -->|"No"| X["Skip"]
  C -->|"Yes"| D{"How to fulfil"}
  D -->|"In stock"| E["Plan packing"]
  D -->|"Open stock batch"| F["Plan packing from batch"]
  D -->|"Externally supplied"| G["Flag only"]
  D -->|"Otherwise"| H["Plan production"]
  E --> I["Save plan and send card: create or postpone"]
  F --> I
  H --> I
  G --> I
```

Missing products or bills of materials are flagged on the card.

## Flow 2: approval and creation

```mermaid
flowchart TD
  A["Button press"] --> B["Read saved plan"]
  B --> C{"Decision"}
  C -->|"Postpone"| D["Suggest again later"]
  C -->|"Create"| E{"Plan found, not created, no duplicate?"}
  E -->|"No"| F["Report it"]
  E -->|"Yes"| G["Create and confirm manufacturing orders"]
  G --> H["Adjust work steps and components"]
  H --> I["Verify and report"]
```

## Flow 3: status report

```mermaid
flowchart TD
  A["Schedule or request"] --> B["Load open orders and production data"]
  B --> C{"Order state"}
  C -->|"Waiting for tracking or overdue"| D["List separately"]
  C -->|"Not started"| E["List as waiting, with reason"]
  C -->|"In production"| F["Show stage, age, delays, urgency"]
  D --> G["Send report in parts"]
  E --> G
  F --> G
```

## Design decisions

- **Human approval:** nothing is created without a button press.
- **Failure handling:** ERP calls are paced and retried, duplicates are checked again, incomplete orders are reported.
- **State:** saved plans and suggested, postponed and created markers.

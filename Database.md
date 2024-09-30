## Data Model

This data model is only a sample. It uses Mermaid syntax documented [here](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) and edited [here](https://mermaid.live/edit#pako:eNp1kU1uwyAQha-CWMcX8K5KvIjUJFV-NpU3Uxg7SAacYahk2b57SZ02Sa3OBt7joW8Yeqm8RplLpJWBmsCWTqRang7H3abYi2HIMt-L3X6VRC7aBhSGP5l-0tcKTMbVwoHFmali4G20H0izo4CK_c0ep2UiXvFDL17X2yJbH4tNakF5x2BceIw9dGAcC08a6R-UxsZ8InUvWhOG8MS8Y-ZPasnrqHiZxvUMu0RwbLi7u1XjgdMFo_AN6eQM_1LkQlokC0anmX9DSslnTNOSedpqrCA2XMrSjSkKkf2hc0rmTBEXknyszz8ithoYb78m8wqakNwW3Lv3dgqNXzlFla0). 

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER {
        string name
        string custNumber
        string sector
    }
    ORDER ||--|{ LINE-ITEM : contains
    ORDER {
        int orderNumber
        string deliveryAddress
    }
    LINE-ITEM {
        string productCode
        int quantity
        float pricePerUnit
    }
```

## Entity description

### CUSTOMER
|Column|Description|
|-|-|
|Customer.name|The name of the customer|
|Customer.custNumber|Unique identifier for the customer|
|Customer.sector|The business sector of the customer|

### ORDER
|Column|Description|
|-|-|
|Order.orderNumber|Unique identifier for each order|
|Order.deliveryAddress|The delivery address for the order|

### LINE-ITEM
|Column|Description|
|-|-|
|Line-Item.productCode|Code representing the product|
|Line-Item.quantity|The number of items ordered|
|Line-Item.pricePerUnit|Price per unit of the product|

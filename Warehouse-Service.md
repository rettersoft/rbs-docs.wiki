# RBS WMS Service

This service provides queries and mutations for warehouse operations.

## Models

Option model have following attributes.

```json
{
    "optionId": "MAIN",
    "data": {
        "assets": [
            {
                "id": "SELLABLE",
                "name": "Sellable",
                "options": {
                    "first": true,
                    "active": true,
                    "ttl": {
                        "val": "exp",
                        "to": "DISCARD"
                    }
                }
            },
            {
                "id": "RESERVED",
                "name": "Reserved",
                "options": {
                    "hold": true
                }
            },
            {
                "id": "SOLD",
                "name": "Sold",
                "options": {
                    "last": true
                }
            },
            {
                "id": "INVEST",
                "name": "Investigation",
                "options": {
                    "ttl": {
                        "val": 864000,
                        "to": "$back"
                    }
                }
            },
            {
                "id": "DISCARD",
                "name": "Discarded"
            }
        ],
        "rules": [
            { "direction": ["SELLABLE", "INVEST"], "options": {} },
            {
                "direction": ["SELLABLE", "RESERVED"],
                "options": {
                    "ttl": {
                        "val": 300,
                        "to": "SELLABLE"
                    }
                }
            },

            { "direction": ["RESERVED", "SOLD"], "options": {} },
            { "direction": ["RESERVED", "SELLABLE"], "options": {} },
            { "direction": ["SOLD", "INVEST"], "options": {} },
            { "direction": ["INVEST", "DISCARD"], "options": {} },
            { "direction": ["INVEST", "SELLABLE"], "options": {} }
        ]
    }
}
```

It's also possible to generate a UML form of options to draw a schema.

```text
[<frame>Project Name|
  [Sellable | optionA: ? | optionB: ?]
  [Reserved | optionA: ? | optionB: ? | optionC: ? ]
  [Discarded | optionA: ? | optionB: ? ]
  [Investigation | optionA: ? | optionB: ? ]

  [Sellable] (optionA: ?) (optionB: ?) -> [Reserved]
  [Sellable] (optionA: ?) (optionB: ?) -> [Investigation]
  [Investigation] (optionA: ?) (optionB: ?) -> [Sellable]
  [Investigation] (optionA: ?) (optionB: ?) -> [Discarded]
  [Sellable] (optionA: ?) (optionB: ?) -> [Discarded]
]
```

Stock models have following attributes.

*type* fields define direction between two stock pools.
For aliases like RESERVE, COMMIT and RESTORE, you don't have to provide proper values for type.
Platform will assign correct pools automatically by your configuration.
But if you want to move stocks between other pools, you have to provide them properly.

```typescript
StockInput {
    type: string
    merchantId: string
    storeId: string
    variantGroupId: string
    sku: string
    qty: number
    ownerId?: string
    exp?: string
    sectionId?: string
}

MoveStockInput {
    from: StockInput
    to: StockInput
}

StockFilter {
    type: string,
    merchantId: string,
    storeId: string,
    variantGroupId: string,
    sku: string
}

StockFilter {
    type: string,
    merchantId: string,
    storeId: string,
    products: [
        {
            variantGroupId: string,
            sku: string
        }
    ]
}
```

## Working With Stocks

**rbs.wms.request.GET_STOCK :** returns current stock for a single product

**Example Request :**

```typescript
{
    "type": "SELLABLE",
    "merchantId": "DEFAULT",
    "storeId": "STORE_A",
    "variantGroupId": "NIKE_AIR",
    "sku": "NIKE_AIR_WHITE_38"
}
```

**Example Response :** { "qty": 10 }
***

**rbs.wms.request.GET_STOCKS :** returns current stocks for a group of products

**Example Request :**

```typescript
{
    "type": "SELLABLE",
    "merchantId": "DEFAULT",
    "storeId": "STORE_A",
    "products": [
        {
            "variantGroupId": "NIKE_AIR",
            "sku": "NIKE_AIR_WHITE_38"
        }
    ]
}
```

**Example Response :**

```typescript
[
    {
        "variantGroupId": "NIKE_AIR",
        "sku": "NIKE_AIR_WHITE_38",
        "qty": 10
    }
]
```

***

**rbs.wms.request.RESERVE_STOCK :** reserves a certain number of products to buy

**Example Request :**

```typescript
{
    "type": "?", // will be overwritten accordingly
    "merchantId": "DEFAULT",
    "storeId": "STORE_A",
    "variantGroupId": "NIKE_AIR",
    "sku": "NIKE_AIR_38_WHITE",
    "ownerId": "SAMPLE_ORDER_ID",
    "qty": 5
}
```

**Example Response :**

```typescript
{
    "direction": [
        "SELLABLE",
        "RESERVED"
    ],
    "qty": 5,
    "ownerId": "SAMPLE_ORDER_ID"
}
```

***

**rbs.wms.request.RESTORE_STOCK :** restores reserved products

**Example Request :**

```typescript
{
    "type": "?",
    "merchantId": "DEFAULT",
    "storeId": "STORE_A",
    "variantGroupId": "NIKE_AIR",
    "sku": "NIKE_AIR_38_WHITE",
    "ownerId": "SAMPLE_ORDER_ID",
    "qty": 5
}
```

**Example Response :**

```typescript
{
    "direction": [
        "RESERVED",
        "SELLABLE"
    ],
    "qty": 5,
    "ownerId": "SAMPLE_ORDER_ID"
}
```

***

**rbs.wms.request.COMMIT_STOCK :** commits reserved products as sold

**Example Request :**

```typescript
{
    "type": "?",
    "merchantId": "DEFAULT",
    "storeId": "STORE_A",
    "variantGroupId": "NIKE_AIR",
    "sku": "NIKE_AIR_38_WHITE",
    "ownerId": "SAMPLE_ORDER_ID",
    "qty": 5
}
```

**Example Response :**

```typescript
{
    "direction": [
        "RESERVED",
        "SOLD"
    ],
    "qty": 5,
    "ownerId": "SAMPLE_ORDER_ID"
}
```

***
# RBS Order Management Service

This service provides queries and mutations for orchestration of various services to manage orders.

## How It Works

OMS waits for a request called "rbs.order.request.INIT" to initiate creating a new order process.

```json
Input [
    {
        "serviceId": "rbs.crm",
        "config": any // GET_PROFILE
    },
    {
        "serviceId": "rbs.cart",
        "config": {
            "cartId": "CART_ID",
            "items": [] // CART_SUMMARY
        }
    },
    {
        "serviceId": "rbs.billing",
        "config": any // SELECTED PAYMENT OPTIONS
    },
    {
        "serviceId": "rbs.logistics",
        "config": {
            "addressId": "ADDRESS_ID",
            "zoneId": "ZONE_ID",
            "pools": SelectedPool[],
        }
    },
]

Phase {
    "phaseId": "PHASE_ID",
    "serviceId": "SERVICE_ID",
}
```

```json
[
    {
        "serviceId": "rbs.address",
        "config": {
            "shipmentAddress": {
                "addressId": "01EYMX24JNP5439ND40RWM3GPS",
                "name": "Test Address",
                "country": "TÜRKİYE",
                "city": "İSTANBUL",
                "district": "ATAŞEHİR"
            },
            "invoiceAddress": {
                "addressId": "01EYMXKC3JPBGRKQVNM3KP3W31",
                "name": "Test Address",
                "country": "TÜRKİYE",
                "city": "İSTANBUL",
                "district": "ATAŞEHİR"
            }
        }
    },
    {
        "serviceId": "rbs.crm",
        "config": {
            "userId": "root"
        }
    },
    {
        "serviceId": "rbs.cart",
        "config": {
            "cartId": "1de255c877",
            "totalPrice": 27,
            "items": [
                {
                    "merchantId": "default",
                    "variantGroupId": "D",
                    "itemId": "768521",
                    "qty": 3,
                    "price": 9,
                    "name": "Peynir"
                }
            ]
        }
    },
    {
        "serviceId": "rbs.billing",
        "config": {
            "paymentMethod": "masterpass"
        }
    },
    {
        "serviceId": "rbs.logistics",
        "config": {
            "zoneId": "ZONE_A",
            "pools": {
                "type": "CARGO",
                "provider": "ARAS_KARGO",
                "storeId": "STORE_A",
                "fee": 9
            }
        }
    }
]
```

### Can Create Order?

OMS sends a request called *"rbs.order.request.CAN_CREATE"* and makes a decision.

```typescript
Output {
    data: true, // or false
}
```

If all services respond with "true", OMS creates a pending order and returns orderId back to the client.

### Pre-Order

After creating pending order, OMS goes through pre-defined phases to create the actual order.
All phase services should implement *rbs.oms.event.PHASE_START*
To respond, service should fire an event called *"rbs.order.event.PHASE_END"* with a proper answer.

```json
// Request Parameters
{
    "input": Input,
    "order": Order,
    "phase": Phase,
    "taskToken": "TASK_TOKEN",
    "type": "PRE-ORDER",
}

// Example Pre Order Phases
[
    {
        "phaseId": "RESERVE-STOCKS",
        "service": "rbs.wms",
        "required": true,
        "async": false,
        "config": {}
    },
    {
        "phaseId": "PAYMENT",
        "service": "rbs.billing",
        "config": {}
    },
    {
        "phaseId": "MANUAL-APPROVAL",
        "service": "rbs.approve",
        "config": {}
    },
    {
        "phaseId": "COMMIT-STOCKS",
        "service": "rbs.wms",
        "required": true,
        "config": {}
    }
]
```

Response: **{ "orderId": "ORDER_ID", "phaseId": "PHASE_ID", "taskToken": "TASK_TOKEN", "accept": true }**

After completing all phases, OMS converts the pending order to an actual order.
If a service rejects on any phase, OMS will call *"rbs.order.event.PHASE_ROLLBACK"* earlier phases.

```json
// Request Parameters
{
    "input": Input,
    "order": Order,
    "phase": Phase,
    "type": "PRE-ORDER",
}
```

After creating ACCEPTED order, an event called "rbs.order.event.CREATED" will be fired.

### Can Add Items?

OMS sends a request called *"rbs.order.request.CAN_ADD_ITEMS"* and makes a decision.

```typescript
Input {
    orderId: "ORDER_ID",
    cartId: "CART_ID"
}

Output {
    data: true, // or false
}
```

### Can Return Items?

OMS sends a request called *"rbs.order.request.CAN_RETURN"* and makes a decision.

```typescript
Input {
    orderId: "ORDER_ID",
    items: ["SUBORDER_ID_1", "SUBORDER_ID_2"]
}

Output {
    data: true, // or false
}
```

### Can Replace Items?

OMS sends a request called *"rbs.order.request.CAN_REPLACE"* and makes a decision.

```typescript
Input {
    orderId: "ORDER_ID",
    items: {
        "SUBORDER_ID_1": { variantGroupId: "VARIANT_GROUP_ID", itemId: "ITEM_ID" },
        "SUBORDER_ID_2": { variantGroupId: "VARIANT_GROUP_ID", itemId: "ITEM_ID2" },
    }
}

Output {
    data: true, // or false
}
```

### Can Cancel Order?

OMS sends a request called *"rbs.order.request.CAN_CANCEL"* and makes a decision.

```typescript
Input {
    orderId: "ORDER_ID",
}

Output {
    data: true, // or false
}
```

## Models

### Shipment Pools

```json
{
    "type": "CARGO | RESERVED",
    "provider": "CARGO_COMPANY_IDENTIFIER (YURTICI_KARGO)",
    "day": "2021-02-01", // the day which order leaves the store
    "slot": ["09:30", "10:00", "12:00"], // cutoff, slot start, slot finish
    "items": [ "ITEM_IDs" ]
}
```

### Order

```json
{
    "orderId": "ORDER_ID",
    "zoneId": "ZONE_ID",
    "ipAddress": "176.227.102.221",
    "channel": "iOS",
    "identity": "rbs.basicauth.enduser | rbs.merchant.user | rbs.trendyol | rbs.ayensoft",
    "identityId": "USER_ID",
    "identityType": "service | user",

    "phase": "PHASE_ID",
    "status": "PENDING | ACCEPTED | REJECTED | CANCELED",

    "profile": {
        "name": "NAME_AND_SURNAME",
        "msisdn": "MSISDN",
        "email": "EMAIL",
        "segments": [
            "segment1", "segment2"
        ]
    },

    "items": [
        {
            "productId": "1234",
            "price": 14.98,
            "taxRate": 10,
            "qty": 1,
            "categories": [
                {
                    "categoryId": "TUM URUNLER"
                }
            ],
            "brands": [
                {
                    "brandId": "RetterMarka"
                }
            ],
            "groups": [
                "groupA"
            ],
            "noDiscount": false,
            "priceToPay": 7.49,
            "taxToPay": 0.6809,
            "priceToPayBeforeTax": 6.81,
            "tempId": 1,
            "appliedDiscount": 0
        }
    ],

    "_totalDiscount": 1,
    "_totalRefunded": 0,
    "_totalTaxToPay": 1.6,
    "_total": 9,
    "_totalPaid": 9,

    "payments": [],

    "refunds": [],

    "promotions": [],

    "shipments": [],

    "invoices": [],

    "createdAt": "TIMESTAMP",
    "createdBy": "USER_ID/SERVICE_ID",
    "updatedAt": "TIMESTAMP",
    "updatedBy": "USER_ID/SERVICE_ID"
}
```

### Payments

```json
[
    {
        "paymentId": "PAYMENT_ID",
        "type": "masterpass",
        "rank": 1,
        "amount": 17186,
        "approvalCode": "BANK_APPROVAL_CODE",
        "bankIca": "BANK_ICA",
        "bankReturnReferenceNo": "BANK_REFERENCE_NO",
        "cardId": "CARD_ID",
        "cardName": "CARD_NAME",
        "createdAt": 1610949252460,
        "eftCode": "EFT_CODE",
        "maskedCardNumber": "552645********57",
        "productName": "Yapı Kredi Trio MasterCard",
        "retrievalReferenceNo": "204207077708",
        "status": "success",
        "stocksDecreased": true
    }
]
```

### User

```json
{
    "userId": "USER_ID",
    "name": "NAME_AND_SURNAME",
    "msisdn": "MSISDN",
    "email": "EMAIL",
    "segments": [
        { "id": "SEGMENT1", "type": "TYPE1" }
    ]
}
```

### Promotions

```json
[
    {
        "promotionId": "PROMOTION_ID",
        "remoteId": "SAP_CODE",
        "applyOnce": true,
        "condition": {
            "minAmount": 20
        },
        "dontCombineOtherPromotions": false,
        "discardMinCartTotal": false,
        "categoryId": "Ali2",
        "gifts": [
            {
                "discount": 50,
                "giftType": "percentDiscount"
            }
        ],
        "itemsDiscounts": [
            {
                "id": "1234",
                "amount": 14.98
            }
        ],
        "totalItemsDiscountMap": {
            "1234": {
                "id": "1234",
                "qty": 1,
                "price": 14.98,
                "discount": 14.98
            }
        },
        "multiplier": 1,
        "appliedDiscount": 14.98,
        "appliedServiceFeeDiscount": 0
    }
]
```

### Shipments

```json
[
    {
        "shipmentId": "SHIPMENT_ID",
        "merchantId": "MERCHANT_ID",
        "storeId": "STORE_ID",

        "address": {
            "addressId": "ADDRESS_ID",
            "name": "Evim",
            "recipient": "ANOTHER_NAME",
            "note": "Zile basmayın lütfen",
            "country": "TÜRKİYE",
            "city": "İSTANBUL",
            "district": "ATAŞEHİR",
            "neighborhood": "ATATÜRK MAH",
            "street": "GARDENYA",
            "building": "B2",
            "floor": "2",
            "door": "5",
            "postalCode": "80300"
        },

        "methods": [
            { "methodId": "METHOD_ID", "type": "CARGO", "provider": "YURTICI_KARGO", "fee": 9 }
        ],

        "items": [
            {
                "itemId": "SUB_ORDER_ID",
                "methodId": "METHOD_ID",
                "variantGroupId": "VARIANT_GROUP_ID",
                "sku": "ITEM_ID",
                "name": "PRODUCT_NAME",
                "qty": 2
            }
        ],

        "createdAt": "TIMESTAMP",
        "createdBy": "USER_ID/SERVICE_ID",
        "updatedAt": "TIMESTAMP",
        "updatedBy": "USER_ID/SERVICE_ID",
        "deliveredAt": "TIMESTAMP",
        "deliveredBy": "COURIER_NAME",
        "status": "DELIVERED"
    }
]
```

### Invoices

```json
[
    {
        "invoiceId": "INVOICE_ID",
        "pdfUrl": "PDF_URL",
        "payments": [ "PAYMENT_ID" ],
        "refunds": [ "REFUND_ID" ],
    }
]
```

## How To Import

```typescript
import RBS from '@rettersoft/rbs-sdk'

const result = await rbs.send({
    action: string,
    data: {
        processId: 'IMPORT_EXISTING_ORDER_AND_SHIPMENT',
        payload: ImportOrder,
    }
    // if you don't send a unique executionId, a sequential identifier will be generated automatically
})
```

```json
ImportOrder {
    "setup": [
        {
            "serviceId": "rbs.crm",
            "config": {
                "acceptedKvkk": boolean,
                "acceptedTerms": boolean,
                "birthDate": "DD/MM/YYYY",
                "channel": string,
                "email": string,
                "firstName": string,
                "lastName": string,
                "phoneNumber": string, // 90...
                "segments": string[],
                "userId": string
            }
        },
        {
            "serviceId": "rbs.cart",
            "config": {
                "cartId": string, // if there is no cart information, feel free to put orderId
                "totalPrice": number
            }
        },
        {
            "serviceId": "rbs.address",
            "config": {
                "shipmentAddress": {
                    "city": string,
                    "addressText": string,
                    "lon": number,
                    "addressId": string,
                    "directions": string,
                    "street": string,
                    "district": string,
                    "floor": string,
                    "building": string,
                    "neighborhood": string,
                    "lat": number,
                    "recipient": string,
                    "note": string,
                    "name": string // an easy to remember name
                },
                "invoiceAddress": {
                    "city": string,
                    "addressText": string,
                    "lon": number,
                    "addressId": string,
                    "directions": string,
                    "street": string,
                    "district": string,
                    "floor": string,
                    "building": string,
                    "neighborhood": string,
                    "lat": number,
                    "name": string, // an easy to remember name
                    "companyName": string,
                    "taxNo": string,
                    "taxOffice": string
                }
            }
        },
        {
            "serviceId": "rbs.logistics",
            "config": {
                "zoneId": string,
                "shipmentId": string,
                "pools": {
                    "type": "CARGO",
                    "provider": "CARGO_COMPANY", // UPS, YURTICI, ARAS, etc.
                    "day": "YYYY-MM-DD" // day the shipment given to the cargo company
                }
            }
        },
        {
            "serviceId": "rbs.oms",
            "config": {
                "orderId": string,
                "items": [
                    {
                        "merchantId": string,
                        "id": string, // suborder id (unique in this order)
                        "variantGroupId": string,
                        "itemId": string, // product id
                        "price": number,
                        "name": string,
                        "storeId": string,
                        "status": "10"
                        // NONE = '10', RETURN = '20', RETURN_ACCEPTED = '25', RETURN_REJECTED = '30', REPLACE = '35', REPLACE_ACCEPTED = '40', REPLACE_REJECTED = '45', CANCEL = '50'
                    }
                ],
                "ip": string,
                "createdAt": number
            }
        }
    ]
}
```


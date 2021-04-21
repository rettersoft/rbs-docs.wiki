Integrating to an RBS project can be done with following actions. These actions can be called via SDK or REST api. Please check our [REST api documentation](https://github.com/rettersoft/rbs-docs/wiki/REST-API).

## Models

### Common Models

```typescript
// IMPORTANT: All price fields are integer. (ACTUAL PRICE * 100)
Price {
    "normal": number, // base price, integer
    "discounted": number, // discounted price, integer
    "priceAfterPromotions": number, // price after all possible promotions applied, integer
    "priceAfterInterest": number // price after all possible interests(like installment interest) applied, integer
}

// All price fields which end with "Str" contains a string formatted by locale.
PriceStr {
    "normal": string, // ₺0,00
    "discounted": string, // ₺0,00
    "priceAfterPromotions": string, // ₺0,00
    "priceAfterInterest": string // ₺0,00
}

AppliedPromotion {
    "promotionId": string, // promotion's ID
    "title": string, // promotion's human readable name
    "appliedDiscount": number, // applied discount for current promotion
    "appliedServiceFeeDiscount": number // applied service fee discount for current promotion
}

AppliedCampaign {
    "campaignId": string, // campaign's ID
    "appliedDiscount": number // applied discount for current campaign
}

ProductImage {
    "id": string // FILE_ID: you can request this file via RBS storage service
}

ProductAttribute {
    "attType": string, // attribute type
    "fieldName": string, // attribute's variable name
    "fieldNameLabel": string, // attribute's name in human readable form
    "valueLabel": string, // attribute's value in human readable form
    "value": any // attribute's actual value
}

Product {
    "images": ProductImage[],
    "attributes": ProductAttribute[],
    "children": Product[]
}

Profile {
    "acceptedKvkk": boolean,
    "acceptedTerms": boolean,
    "birthDate": string, // DD/MM/YYYY
    "communicationByEmail": boolean,
    "communicationByPhone": boolean,
    "email": string,
    "emailConfirmed": boolean,
    "emailConfirmedAt": timestamp, // milliseconds
    "firstName": string,
    "gender": "M", // M: male, F: female, U: unknown
    "lastName": string,
    "phoneNumber": string, // 905001234567
    "phoneNumberConfirmed": boolean,
    "phoneNumberConfirmedAt": timestamp, // milliseconds
    "priceSegment": string,
    "receivePromotionalContent": boolean,
    "registrationChannel": string,
    "tags": string[],
    "uid": string,
    "userExtraInformation": {
        "registrationType": string
    }
}

enum SuborderStatus {
    CANCEL = '50',
    NONE = '10',
    RETURN = '20',
    REPLACE = '35',
}
```

### Order Model

```typescript
Order {
    "itemTypeTotals": {
        "serviceFee": {
            "totalPriceWithTax": Price,
            "totalPriceWithTaxStr": PriceStr
        },
        "product": {
            "totalPriceWithTax": Price,
            "totalPriceWithTaxStr": PriceStr
        }
    },
    "promotionDiscount": 0,
    "promotionDiscountStr": "₺0,00",
    "serviceFeeDiscount": 0,
    "serviceFeeDiscountStr": "₺0,00",
    "totalPriceWithTax": Price,
    "totalPriceWithTaxStr": PriceStr,
    "totalPriceWithoutTax": Price,
    "totalPriceWithoutTaxStr": PriceStr,
    "appliedCampaigns": AppliedCampaign[],
    "campaignDiscount": 0,
    "campaignDiscountStr": "₺0,00",
    "totalDiscount": 0,
    "totalDiscountStr": "₺0,00",
    "productCount": 0,
    "appliedPromotions": AppliedPromotion[],
    "promotionSuggestions": {
        "minAmountForFreeServiceFee": 0
    },
    "items": [
        {
            // service fee
            "itemType": string, // product | serviceFee | bag
            "qty": 1,
            "totalPriceWithTax": Price,
            "totalPriceWithTaxStr": PriceStr,
            "priceWithTax": Price,
            "priceWithTaxStr": PriceStr,
            "priceWithoutTax": Price,
            "priceWithoutTaxStr": PriceStr
        },
        {
            // product
            "merchantId": string, // default
            "variantGroupId": string,
            "itemId": string,
            "qty": number,
            "product": Product,
            "stock": number,
            "bundleType": string, // bundle | child | none
            "itemType": string, // product | serviceFee | bag
            "totalPriceWithTax": Price,
            "totalPriceWithTaxStr": PriceStr,
            "priceWithTax": Price,
            "priceWithTaxStr": PriceStr,
            "priceWithoutTax": Price,
            "priceWithoutTaxStr": PriceStr
        },
        {
            // returned product
            "merchantId": string, // default
            "variantGroupId": string,
            "itemId": string,
            "qty": number,
            "product": Product,
            "stock": number,
            "bundleType": string, // bundle | child | none
            "itemType": string, // product | serviceFee | bag
            "totalPriceWithTax": Price,
            "totalPriceWithTaxStr": PriceStr,
            "priceWithTax": Price,
            "priceWithTaxStr": PriceStr,
            "priceWithoutTax": Price,
            "priceWithoutTaxStr": PriceStr
        }
    ],
    "suborders": [
        {
            // service fee
            "itemType": string, // product | serviceFee | bag
            "qty": 1,
            "quantityCoefficient": float, // default 1
            "amount": number,
            "updatedAt": timestamp, // milliseconds
            "id": string // suborder id
        },
        {
            // product
            "merchantId": string, // default
            "variantGroupId": string,
            "itemId": string,
            "qty": 1,
            "bundleType": string, // bundle | child | none
            "itemType": string, // product | serviceFee | bag
            "quantityCoefficient": float, // default 1
            "amount": number,
            "updatedAt": timestamp, // milliseconds
            "id": string, // suborder id
            "storeId": string, // default
            "status": SuborderStatus
        },
        {
            // returned product
            "merchantId": string, // default
            "variantGroupId": string,
            "itemId": string,
            "qty": 1,
            "bundleType": string, // bundle | child | none
            "itemType": string, // product | serviceFee | bag
            "quantityCoefficient": float, // default 1
            "amount": number,
            "updatedAt": timestamp, // milliseconds
            "id": string, // suborder id
            "storeId": string, // default
            "status": SuborderStatus,
            "reason"?: string,
            "responsible"?: string,
            "returnedAt": timestamp // milliseconds
        }
    ],
    "tags": string[], // gift
    "orderId": "ORDER_ID",
    "zoneId": "ZONE_ID",
    "ip": "IP_ADDRESS",
    "invoiceAddress": Address,
    "shipmentAddress": Address,
    "profile": Profile,
    "createdAt": timestamp, // milliseconds
    "createdBy": string, // internal user id or service id
    "updatedAt": timestamp, // milliseconds
    "updatedBy": string // internal user id or service id
    "isCancelled"?: boolean
}
```

### Shipment Model

```typescript
type Slot = [ string, string ] // ["HH:mm", "HH:mm"]

ShipmentPool {
    "type": string, // currently: CARGO,  possible other options: RESERVED, ON_DEMAND, SELF
    "provider": string, // AYKARGO, AYKARGO_EXPRESS, ARASKARGO, YURTICI_KARGO
    "date"?: string, // YYYY-MM-DD
    "slot"?: Slot,
    "storeId": string, // default
    "fee": number // service fee
}

Shipment {
    "items": [
        {
            // service fee
            "itemType": string, // product | serviceFee | bag
            "qty": 1,
            "totalPriceWithTax": Price,
            "totalPriceWithTaxStr": PriceStr,
            "priceWithTax": Price,
            "priceWithTaxStr": PriceStr,
            "priceWithoutTax": Price,
            "priceWithoutTaxStr": PriceStr
        },
        {
            // product
            "merchantId": string, // default
            "variantGroupId": string,
            "itemId": string,
            "qty": number,
            "product": Product,
            "stock": number,
            "bundleType": string, // bundle | child | none
            "itemType": string, // product | serviceFee | bag
            "totalPriceWithTax": Price,
            "totalPriceWithTaxStr": PriceStr,
            "priceWithTax": Price,
            "priceWithTaxStr": PriceStr,
            "priceWithoutTax": Price,
            "priceWithoutTaxStr": PriceStr
        },
        {
            // returned product
            "merchantId": string, // default
            "variantGroupId": string,
            "itemId": string,
            "qty": number,
            "product": Product,
            "stock": number,
            "bundleType": string, // bundle | child | none
            "itemType": string, // product | serviceFee | bag
            "totalPriceWithTax": Price,
            "totalPriceWithTaxStr": PriceStr,
            "priceWithTax": Price,
            "priceWithTaxStr": PriceStr,
            "priceWithoutTax": Price,
            "priceWithoutTaxStr": PriceStr
        }
    ],
    "suborders": [
        {
            // product
            "merchantId": string, // default
            "variantGroupId": string,
            "itemId": string,
            "qty": 1,
            "bundleType": string, // bundle | child | none
            "itemType": string, // product | serviceFee | bag
            "quantityCoefficient": float, // default 1
            "amount": number,
            "updatedAt": timestamp, // milliseconds
            "id": string, // suborder id
            "storeId": string, // default
            "status": SuborderStatus
        },
        {
            // returned product
            "merchantId": string, // default
            "variantGroupId": string,
            "itemId": string,
            "qty": 1,
            "bundleType": string, // bundle | child | none
            "itemType": string, // product | serviceFee | bag
            "quantityCoefficient": float, // default 1
            "amount": number,
            "updatedAt": timestamp, // milliseconds
            "id": string, // suborder id
            "storeId": string, // default
            "status": SuborderStatus,
            "reason"?: string,
            "responsible"?: string,
            "returnedAt": timestamp // milliseconds
        }
    ],
    "pool": ShipmentPool
    "orderId": "ORDER_ID",
    "shipmentId": "SHIPMENT_ID",
    "zoneId": "ZONE_ID",
    "merchantId": "MERCHANT_ID",
    "address": Address,
    "profile": Profile,
    "createdAt": timestamp, // milliseconds
    "createdBy": string, // internal user id or service id
    "updatedAt": timestamp, // milliseconds
    "updatedBy": string, // internal user id or service id
    "isCancelled"?: boolean,
    "cannotCancel"?: boolean,
    "boxes"?: string[],
    "note"?: string, // shipment note
    "doNotRingBell"?: boolean,
    "contactlessPayment"?: boolean
}
```

For more information about Shopping Cart related fields please check our [Cart Service](https://github.com/rettersoft/rbs-docs/wiki/Cart-Service).

## Push Stocks

It's possible to increase / decrease stocks as well as to overwrite them directly.
If you want to overwrite the current value, you should send overwrite attribute as TRUE.

Action name: `rbs.process.request.START`

Post body:

```
{
    processId: 'PUSH_STOCKS',
    payload: {
        merchantId: string,
        storeId: string,
        variantGroupId: string,
        itemId: string,
        qty: number,
        overwrite?: boolean
    }
}
```

## Updating Shipment Details in Simple Warehouse Integrations

In order to update status of a shipment, you should start a specific process with following payload.

Action name: `rbs.process.request.START`

Post body:

```
{
    processId: 'SHIPMENT_JOURNEY',
    payload: {
        orderId: 'ORDER_ID',
        shipmentId: 'SHIPMENT_ID',

        status: 'PACKAGING' // current status
        boxes?: ['BARCODE_1', 'BARCODE_2'] // send this if logistics provider got the boxes ready
        trackingUrl?: 'url' // cargo tracking url
        courierName?: 'NAME SURNAME' // courier name
        cannotCancel?: true // from now on, no one can cancel this order
    }
}

```

## Commit Order

If the order is provisioned, you can commit final changes by starting following process.
You should send actual weight in quantityCoefficient instead of products' attribute values.

Action name: `rbs.process.request.START`

Post body:
```
{
    processId: 'ORDER_COMMIT',
    payload: {
        orderId: 'STRING',
        changes: [
            { id: 'SUBORDER_ID', quantityCoefficient: number }
        ]
    }
}
```

## Cancel Order

Action name: `rbs.process.request.START`

Post body:
```
{
    processId: 'CANCEL_ORDER',
    payload: { 
        orderId: 'ORDER_ID',
        reason: 'STRING',
        comment: 'STRING'
    }
}
```

## Export Data From RBS

If you want realtime data (order, shipment, user, etc.) updates from RBS,
you should provide an endpoint to receive them. 
Every change triggers a process called "EXPORT" and send the data to your endpoint accordingly.


# RBS WMS Service

This service provides queries and mutations for warehouse operations.

## Methods

Stock service uses *Asset Diagram Service* in background to manage stocks.

### rbs.wms.request.UPDATE_STOCK

```typescript
{
    "merchantId": string, // default
    "storeId": string,
    "variantGroupId": string,
    "itemId": string,
    "qty": number // negative (decrease) or positive (increase) integer
}
```

### rbs.wms.request.SET_STOCK

```typescript
{
    "merchantId": string, // default
    "storeId": string,
    "variantGroupId": string,
    "itemId": string,
    "qty": number // overwrites current value
}
```

### rbs.wms.request.LIST_STOCKS

```typescript
[
    {
        "type": "$active",
        "variantGroupId": string,
        "itemId": string,
        "merchantId": string
    }
]
```

### rbs.wms.request.SUBSCRIBE

```typescript
{
    "variantGroupId": string,
    "itemId": string,
    "zoneId"?: string,
}
```

### rbs.wms.request.UNSUBSCRIBE

```typescript
{
    "variantGroupId": string,
    "itemId": string,
    "zoneId"?: string,
}
```

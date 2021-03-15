# RBS WMS Service

This service provides queries and mutations for warehouse operations.

## Methods

Stock service uses *Asset Diagram Service* in background to manage stocks.

### rbs.wms.request.UPDATE_STOCK

```typescript
{
    "type": string, // SELLABLE
    "merchantId": string, // default
    "storeId": string,
    "variantGroupId": string,
    "sku": string,
    "qty": number // negative (decrease) or positive (increase) integer
}
```

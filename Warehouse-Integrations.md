# Warehouse Integrations

...

## Push Stocks

It's possible to increase / decrease stocks as well as to overwrite them directly.
If you want to overwrite the current value, you should send overwrite attribute as TRUE.

```typescript
rbs.send({
    action: 'rbs.process.request.START',
    data: {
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
})
```

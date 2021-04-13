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

## Commit Order

If the order is provisioned, you can commit final changes by starting following process.
You should send actual weight in quantityCoefficient instead of products' attribute values.

```typescript
rbs.send({
    action: 'rbs.process.request.START',
    data: {
        processId: 'ORDER_COMMIT',
        payload: {
            orderId: 'STRING',
            changes: [
                { id: 'SUBORDER_ID', quantityCoefficient: number }
            ]
        }
    }
})
```

## Export Data From RBS

If you want realtime data (order, shipment, user, etc.) updates from RBS,
you should provide an endpoint to receive them. 
Every change triggers a process called "EXPORT" and send the data to your endpoint accordingly.


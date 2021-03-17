# RBS Cart Service

## Models



```
ChangeQtyInput{
    merchantId: string
    variantGroupId: string
    itemId: string
    cartId?: string // Default value is the default cart of the user
    qty?: number // Default value is 1
}
 GetCartInput{
    serviceFee: number
    cartId?: string // Default value is the default cart of the user
    segmentId?: string // Default segmentId is used as default value
    zoneId?: string // Default zoneId is used as default value
}
CartItem{
    merchantId: string
    variantGroupId: string
    itemId: string
    qty: number
    product: {
        images: string[]
        attributes: any[]
    }
    stock: number
    price: {
        normal: number,
        discounted: number,
        priceToPay: number
    }
}
Cart{
    totalPrice: number
    items:CartItem[]
}
CartSummary extends Cart{

    totalPriceToPay: number
    serviceFeeDiscount: number
    discount: number
    promotionSuggestions: {
        minAmountForFreeServiceFee?: number
    }
    appliedPromotions: {
      title: string,
      appliedDiscount: number,
      appliedServiceFeeDiscount: number
    }[]
}


All price values are integers and their unit is penny.
```

## Actions

**rbs.cart.request.CREATE:** creates new cart

`() -> (cartId: string)`


***

**rbs.cart.request.ADD_ITEM:** adds item to cart

`(addItemInput: ChangeQtyInput) -> ()`

***


***

**rbs.cart.request.REMOVE_ITEM:** removes item from cart

`(removeItemInput: ChangeQtyInput) -> ()`

***


**rbs.cart.request.SUMMARY:** gets cart summary

`(promotionId: GetCartInput) -> (CartSummary|Cart)`


***



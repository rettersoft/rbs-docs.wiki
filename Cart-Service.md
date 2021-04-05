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

type CartType = "favorite"

GetCartInput{
    serviceFee: number
    cartId?: string // Default value is the default cart of the user
    segmentId?: string // Default segmentId is used as default value
    zoneId?: string // Default zoneId is used as default value
    cartType?: CartType
    couponCode?: string
    installmentInterestRate?: number
}

Price {
    normal: number
    discounted: number
    priceAfterPromotions: number
    priceAfterInterest: number
}

ChildProduct {
    variantGroupId: string
    id: string
    qty: number
}

Product {
    images: string[]
    attributes: any[]
    children?: ChildProduct[]
}

type ItemType = "product"|"serviceFee"|"bag"  

CartItem {
    itemType: ItemType
    qty: number
    priceWithTax: Price
    priceWithoutTax: Price
}

type BundleType = "bundle"|"child"|"none"

ProductItem extends CartItem {
    itemType: "product"
    merchantId: string
    variantGroupId: string
    itemId: string
    stock: number
    product: Product
    bundleType: BundleType
    bundleId?: string
}

type Item = CartItem|ProductItem

Cart {
    totalPriceWithTax: Price
    totalPriceWithoutTax: Price
    items: Item[]
}

CartSummary extends Cart {
    serviceFeeDiscount: number
    promotionDiscount: number
    promotionSuggestions: {
        minAmountForFreeServiceFee?: number
    }
    appliedPromotions: {
      title: string,
      appliedDiscount: number,
      appliedServiceFeeDiscount: number
    }[]
    appliedCampaigns: {
        campaignId: string
        appliedDiscount: number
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

`(promotionId: GetCartInput) -> (CartSummary)`


***



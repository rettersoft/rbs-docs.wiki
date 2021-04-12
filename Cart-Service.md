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
PriceStr {
    normal: string
    discounted: string
    priceAfterPromotions: string
    priceAfterInterest: string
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
    priceWithTaxStr: PriceStr
    priceWithoutTax: Price
    priceWithoutTaxStr: PriceStr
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

type BagType = "regular"|"ice" 

export class BagItem extends CartItem {
    itemType: "bag"
    bagType: BagType
}

type Item = CartItem|ProductItem|BagItem

Cart {
    totalPriceWithTax: Price
    totalPriceWithTaxStr: PriceStr
    totalPriceWithoutTax: Price
    totalPriceWithoutTaxStr: PriceStr
    items: Item[]
}

CartSummary extends Cart {
    serviceFeeDiscount: number
    serviceFeeDiscountStr: string
    promotionDiscount: number
    promotionDiscountStr: string
    promotionSuggestions: {
        minAmountForFreeServiceFee?: number
        minAmountForFreeServiceFeeStr?: string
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



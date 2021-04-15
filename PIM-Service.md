### RBS Notification Service
___

#### Actions: 
- __rbs.pimproduct.request.GET_PRODUCTS__

``` typescript
const input = {
    scanAll?: boolean // default: false
    limit?: number, //default: 50 #per-page
    startIndex?: string // default: undefined
}
```
``` typescript
const response =  {
    products: PimProduct[],
    nextStartIndex?: string // nextToken in order to retrieve next page
} 
```
#### Actions: 
- __rbs.pimproduct.request.LIST_EXPORTS__

``` typescript
const response =  ExportExecution[]
```



___

#### Models

``` typescript
const ExportExecution: {
    status: string,
    startDate: Date,
    stopDate: Date,
    url: string | null,
}
```



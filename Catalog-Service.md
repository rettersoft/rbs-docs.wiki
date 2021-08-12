# RBS Catalog Service

## Models

[All Catalog Service Models](Catalog-Service-Models)

### Actions
---

- **rbs.product.get.DATA**


```javascript
const input = {
    variantGroupId: string
    id: string
    modelName: string
    merchantId?: string = 'default'
    zoneId?: string = 'default'
    segment?: string = 'default'
    inStock?: boolean
}
```
``` javascript
const response = CatalogResponseItem
```
---

- **rbs.product.get.SOME**

``` javascript
const input = {
    modelName: string // rbs.pimproduct
    ids: [ {
        variantGroupId: string,
        id: string,
        merchantId: string? // Default: default
    }],
    zoneId: string?, //default: 'default'
    segment: string?, //default: 'default'
    locale: string?, //default: tr_TR
    inStock: boolean?
}
```

- **rbs.product.request.STOCK**
``` javascript
const input = {
    modelName: string, // default: 'rbs.pimproduct'
    variantGroupId: string,
    zoneId: string? // default: 'default'
}
```
```javascript
const response = [] {
    variantGroupId: string,
    itemId: string,
    stockStatus: string, // HIGH, LOW, NONE, 10,9...1
    merchantId: string,
    zoneId :string
}
```
---
```javascript
const response = CatalogResponseItem[]
```
---

 - **rbs.catalog.request.SEARCH**


`(modelName:string, locale:string? = 'tr_TR', filters:[SearchFilterValue]?, searchTerm:string?,size: int? = 20, inStock: bool? = false, sortAttribute: string? = 'price', sortOrder:string? = 'asc') -> [CatalogItem]`

Search action searches products in projects product catalog.

---

- **rbs.catalog.request.AGGREGATE**


`(categoryId:string, locale: string, filters: [SearchFilterValue], searchTerm:string, inStock:bool) -> [Product]`

Aggregate action fetches the filter aggregations for a search. It is mostly be called together with search action.

---

 - **rbs.categories.get.DATA**


``` javascript
const request = {
     locale?: string, // default: tr_TR
     zoneId?: string,
     segment?: string,
     inStock?: boolean     
}
```
``` javascript
const response = CategoryTree 
```
Returns the category tree for the project.
---

- **rbs.catalog.request.UPDATE_ITEM**

```
(id: string, variantGroupId: string, modelName: string, attributes: any, images: any[], itemType: string)
```
Updates catalog item

---

- **rbs.catalog.request.DELETE_ITEM**

```
(id: string, variantGroupId: string, modelName: string)
```
Removes catalog item

---

- **rbs.catalog.get.SUGGEST**


```javascript
const input = {
    modelName: string,
    field: string,
    query: string,
}
```

```javascript
const resposne = string[]
```
---

- **rbs.product.get.MOST_SEARCHED**


```javascript
const input = {
   locale: string? // Default: tr_TR
}
```

```javascript
const response = string[]
```

---

- **rbs.catalog.request.GET_MODEL_CONFIG**


```javascript
const input = {
   modelName: string? // Default: PROJECT
}
```

```javascript
const response = ModelConfig
```


## Attribute Types

##### `ID = "ID"`
##### `IMAGE = "IMAGE"`
##### `TEXT = "TEXT"`
##### `LONG_TEXT = "LONG_TEXT"`
##### `NUMBER = "NUMBER"`
##### `BOOL = "BOOL"`
##### `LIST = "LIST"`
##### `VARIANT = "VARIANT"`
##### `BLOB = "BLOB"`

### Events

- **rbs.catalog.event.CONFIG_UPDATED**

``` javascript
const response = {
    modelName: string, // 'PROJECT', 'rbs.pimproduct'
    config: ModelConfig | ProjectConfig
}

```
---
- **rbs.product.event.UPDATED**
``` javascript
const response = CatalogItem
```

---
- **rbs.product.event.CREATED**
``` javascript
const response = {
     modelName: string,
     variantGroupId: string,
     id: string,
}
```



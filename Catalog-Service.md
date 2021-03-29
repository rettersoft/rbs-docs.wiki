# RBS Catalog Service

## Models

[All Catalog Service Models](Catalog-Service-Models)

## Actions

**rbs.product.get.SOME**

`(productIds:String) -> [Product]`

Example productIds:

4600702095791|8714100918425


***

[**rbs.catalog.request.SEARCH**](#catalog-search)


`(modelName:string, locale:string? = 'tr_TR', filters:[SearchFilterValue]?, searchTerm:string?,size: int? = 20, inStock: bool? = false, sortAttribute: string? = 'price', sortOrder:string? = 'asc') -> [CatalogItem]`

Search action searches products in projects product catalog.

***



**rbs.catalog.request.AGGREGATE**


`(categoryId:string, locale: string, filters: [SearchFilterValue], searchTerm:string, inStock:bool) -> [Product]`

Aggregate action fetches the filter aggregations for a search. It is mostly be called together with search action.

***

[**rbs.categories.get.DATA**](#catalog-get-categories)

`(locale: string? = 'en_US') -> CategoryTree`

Returns the category tree for the project.

***

[**rbs.catalog.request.UPDATE_ITEM**](#catalog-update-item)

```
(id: string, variantGroupId: string, modelName: string, attributes: any, images: any[], itemType: string)
```
Updates catalog item

***

[**rbs.catalog.request.DELETE_ITEM**](#catalog-remove-item)

```
(id: string, variantGroupId: string, modelName: string)
```
Removes catalog item

---

- __rbs.catalog.get.SUGGEST__

Input: 
```
{
    modelName: string,
    field: string,
    query: string,
}
```
Response: 
```
string[]
```
---

- __rbs.product.get.MOST_SEARCHED__

Input: 
```
{
   locale: string? // Default: tr_TR
}
```
Response: 
```
string[]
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

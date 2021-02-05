# RBS Catalog Service

## Models

[All Catalog Service Models](Catalog-Service-Models)

## Actions

**rbs.catalog.request.GET_PRODUCTS**

`(productIds:String) -> [Product]`

Example productIds:

4600702095791|8714100918425


***

**rbs.product.request.SEARCH**


`(categoryId:string, culture:string, filters:[SearchFilterValue], searchTerm:string, int, size:int, inStock:bool, sortBy:string = 'price', sortOrder:string = 'desc') -> [Product]`

Search action searches products in projects product catalog.

***



**rbs.product.request.AGGREGATE**


`(categoryId:string, culture:string, filters:[SearchFilterValue], searchTerm:string, inStock:bool) -> [Product]`

Aggregate action fetches the filter aggregations for a search. It is mostly be called together with search action.

***

[**rbs.product.request.GET_CATEGORIES**](#catalog-get-categories)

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

## Attribute types

`ID = "ID"`

`IMAGE = "IMAGE"`

`TEXT = "TEXT"`

`LONG_TEXT = "LONG_TEXT"`

`NUMBER = "NUMBER"`

`BOOL = "BOOL"`

`LIST = "LIST"`

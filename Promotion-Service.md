# RBS Promotion Service

## Models

[All Promotion Service Models](Promotion-Service-Models)

## Actions

**rbs.promotion.request.GET_ALL:** returns all promotions

`() -> [Promotion[]]`

***

**rbs.promotion.request.GET:** returns specific promotion

`(promotionId: string) -> [Promotion]`


***

**rbs.promotion.request.CREATE:** creates new promotion

`(promotion: [Promotion]) -> (promotionId: string)`

***


**rbs.promotion.request.UPDATE:** updates existing promotion

`(promotion: [Promotion]) -> (promotionId: string)`


***


**rbs.promotion.request.DELETE:** deletes existing promotion

`(promotionId: string) -> ()`


***



### Actions

```
LIST_CONTENTS = 'rbs.cms.request.LIST_CONTENTS',
UPSERT_CONTENT = 'rbs.cms.request.UPSERT_CONTENT',
GET_CONTENT = 'rbs.cms.request.GET_CONTENT',
```

### Models

```
export class Content {

    @IsDefined()
    @IsString()
    id: string

    @IsDefined()
    @ValidateNested({ each: true })
    @Type(() => Widget)
    widgets: Widget[]
}

export class Widget {

    @IsDefined()
    @IsString()
    id: string

    @IsDefined()
    @ArrayNotEmpty()
    @ValidateNested({ each: true })
    @Type(() => LocalizedValue)
    title: LocalizedValue[]

    @IsDefined()
    @ArrayNotEmpty()
    @ValidateNested({ each: true })
    @Type(() => Line)
    lines: Line[]
}

export class Line {

    @IsDefined()
    @IsString()
    id: string

    @IsDefined()
    @ValidateNested({ each: true })
    @Type(() => RelatedItem)
    relatedItems: RelatedItem[]
}

export class RelatedItem {
    @IsDefined()
    @IsString()
    itemType: string

    @IsDefined()
    @IsString()
    itemId: string
}

export class LocalizedValue {

    @IsDefined()
    @IsString()
    locale: string

    @IsDefined()
    @IsString()
    value: string
}
```

### Example Single Content

```
{
    "id": "icerik1",
    "title": "Pınar Beyaz’lı San Sebastian Cheesecake",
    "widgets": [
        {
            "id": "ingredients",
            "title": "Malzemeler",    
            "lines": [
                {
                    "id": "line1",
                    "relatedItems": [
                        {
                            "itemType": "rbs.product",
                            "itemId": "skuPınarSüt"
                        },
                        {
                            "itemType": "rbs.promotion",
                            "itemId": "promotionPınarSütTarifPaketi"
                        }
                    ],
                    "content": "2 bardak süt"                    
                },
                {
                    "id": "line2",
                    "relatedItems": [
                        {
                            "itemType": "rbs.promotion",
                            "itemId": "promotionPınarlaSaglikliYasam"
                        }
                    ],
                    "content": "2 yumurta"
                },
                {
                    "id": "line3",
                    "relatedItems": [
                        {
                            "itemType": "rbs.product",
                            "itemId": "skuPınarBeyaz"
                        },
                        {
                            "itemType": "rbs.promotion",
                            "itemId": "promotionPınarBeyazKampanyasi"
                        }
                    ],
                    "content": "1 paket Pınar Beyaz"
                },
                {
                    "id": "line4",
                    "relatedItems": [
                        {
                            "itemType": "rbs.product",
                            "itemId": "skuPınarEksiKrema"
                        },
                        {
                            "itemType": "rbs.promotion",
                            "itemId": "promotionPinarliTarifYarismasi"
                        }
                    ],
                    "content": "1 paket Pınar Ekşi Krema"
                }
            ]
        },
        {
            "id": "howTo",
            "title": "Nasil yapilir?",
            "lines": [
                
                {
                    "id": "line1",
                    "relatedItems": [
                        {
                            "itemType": "rbs.product",
                            "itemId": "skuPınarBeyaz"
                        }
                    ],
                    "content": "Mikser makinesinde, Pınar Beyaz ile pudra şekerini pürüzsüz bir kıvam alana kadar çırpın."
                },
                {
                    "id": "line2",
                    "content": "Yumurtaları ve unu da ilave ederek karışımı birbirine yedirin."
                },
                {
                    "id": "line3",
                    "relatedItems": [
                        {
                            "itemType": "rbs.product",
                            "itemId": "skuPınarSüt"
                        },
                        {
                            "itemType": "rbs.product",
                            "itemId": "skuPınarEksiKrema"
                        }
                    ],
                    "content": "Üzerine krema, süt ve ekşi kremayı ilave edin."
                }
            ]
        }
    ],
    "relatedItems": [
        {
            "itemType": "rbs.product",
            "itemId": "skuPınarSüt"  
        },
        {
            "itemType": "rbs.product",
            "itemId": "skuPınarBeyaz"  
        },
        {
            "itemType": "rbs.product",
            "itemId": "skuPınarEksiKrema"  
        },
        {
            "itemType": "rbs.promotion",
            "itemId": "promotionPınarSütTarifPaketi"
        },
        {
            "itemType": "rbs.promotion",
            "itemId": "promotionPinarliTarifYarismasi"
        },
        {
            "itemType": "rbs.promotion",
            "itemId": "promotionPınarlaSaglikliYasam"
        },
        {
            "itemType": "rbs.promotion",
            "itemId": "promotionPınarBeyazKampanyasi"
        }
    ]
}
```
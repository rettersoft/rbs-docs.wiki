## Rbs Core Service

#### Service Manifest

* ``lifeCycleEvents``
  if you set this field to 'false' you miss the INTALL/UNINSTALL actions. default: true

```js
{
    ServiceManifestModel
    {
        id: string
        name: string
        description: string
        handler ? : string
        eventHandler ? : string
        actions: IActions
        secretKey: string
        pricing: IPricing[]
        links ? : ILinkItem[]
        serviceParameters ? : string[]
        dependsOn ? : string[]
        lifeCycleEvents ? : boolean
    }

    LinkItem
    {
        title: string
        url: string
    }

    Actions
    {
        sends: string[]
        receives: string[]
    }

    Pricing
    {
        action: string
        time ? : number
        qty ? : number
        tiers: ITierItem[]
    }

    TierItem
    {
        qtyLimit ? : number
        timeLimit ? : number
        price: number
        currency: string
    }
}
```

## Project Template Sample

```yaml
environments:
  apiKey: $PARAM(ApiKey)
  DummyUndefinedWithDefaultValue: $PARAM(DummyUndefinedWithDefaultValue, "DummyUndefinedWithDefaultValue-default-value")
  UndefinedValue: $PARAM(UndefinedValue)
roles:
  - roleName: test_role
    delegatedBy:
      - rbs.test
    permissions:
      sends:
        - rbs.*
      receives:
        - rbs.*
services:
  - serviceId: rbs.one
    attachedRoles:
      - test_role
    parameters:
      testParam: $ENV(apiKey)
  - serviceId: rbs.two
    parameters:
      testParam: $ENV(DummyUndefinedWithDefaultValue)
  - serviceId: rbs.three
    parameters:
      testParam: $ENV(UndefinedValue)
  - serviceId: rbs.four
    parameters:
      testParam: $ENV(undefined_valKsjmshhb, "default-env-value-valKsjmshhb")
  - serviceId: rbs.four

```

## CoDB Actions

* [rbs.core.request.PUT_DOCUMENT](#rbscorerequestput_document)

* [rbs.core.request.DOCUMENT](#rbscorerequestdocument)

* [rbs.core.get.DOCUMENT](#rbscoregetdocument)

* [rbs.core.request.LIST_DOCUMENTS](#rbscorerequestlist_documents)

* [rbs.core.request.LIST_COLLECTIONS](#rbscorerequestlist_collections)

* [rbs.core.request.DELETE_DOCUMENT](#rbscorerequestdelete_document)

* [rbs.core.request.DELETE_COLLECTION](#rbscorerequestdelete_collection)

### rbs.core.request.PUT_DOCUMENT
- path format is: 
  
```/collection-name-1/document-name-1/.../collection-name-n/document-name-n```

- ⚠️If you set document name to ```{auto}```, CoDB will generate sortable unique id. 

```javascript
Input: Item

Item {
    path: string // required
    data: object // required
}

Output: {
    data: object
    path: string
    collection: string
    updateToken: string
    createdAt: string // ISO
    updatedAt: string // ISO
}
```

---

### rbs.core.request.DOCUMENT

```javascript
Input: Item

Item {
    path: string // required
}

Output: same
output
rbs.core.request.PUT_DOCUMENT
action
```

Output: [rbs.core.request.PUT_DOCUMENT](#rbscorerequestput_document)

---

### rbs.core.get.DOCUMENT

Get data from cache (cache ttl is 300 second)

```javascript
Input: Item

Item
{
    path: string // required
}
```

Output: [rbs.core.request.PUT_DOCUMENT](#rbscorerequestput_document)

---

### rbs.core.request.LIST_DOCUMENTS
- ⚠️If limited items data size greater than 1Mb, CoDb will set limit automatically 
```javascript
Input: Item

Item {
    collection: string // required
    limit: number //otional
}

Output: {
    data: string[] // document paths
    _lastEvaluatedKey: object | null
} 
```

---

### rbs.core.request.LIST_COLLECTIONS

```javascript
Input: Item

Item {
    document: string // required
}

Output: {
    data: string[] // collection paths
} 
```

---

### rbs.core.request.DELETE_DOCUMENT

```javascript
Input: Item

Item {
    path: string // required
}

Output: no content 
```

---


### rbs.core.request.DELETE_COLLECTION

```javascript
Input: Item

Item {
    collection: string // required
}

Output: no content 
```

---
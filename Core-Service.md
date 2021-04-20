## Rbs Core Service

#### Service Manifest
* ``lifeCycleEvents``
  if you set this field to 'false' you miss the INTALL/UNINSTALL actions. default: true
```js
{
    ServiceManifestModel {
        id: string
        name: string
        description: string
        handler?: string
        eventHandler?: string
        actions: IActions
        secretKey: string
        pricing: IPricing[]
        links?: ILinkItem[]
        serviceParameters?: string[]
        dependsOn?: string[]
        lifeCycleEvents?: boolean
    }

    LinkItem {
        title: string
        url: string
    }

    Actions {
        sends: string[]
        receives: string[]
    }

    Pricing {
        action: string
        time?: number
        qty?: number
        tiers: ITierItem[]
    }

    TierItem {
        qtyLimit?: number
        timeLimit?: number
        price: number
        currency: string
    }
}
```

## Example Project Template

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

### Actions

```js
rbs.core.request.PUT_DOCUMENT
{
    "path": "/examplepath", //required
    "data":"AnyData", //required
    "ttlInSeconds": 60 // optional
}

rbs.core.request.DOCUMENT
{
    "path": "/examplepath"
}

rbs.core.request.DELETE_DOCUMENT
{
    "path": "/examplepath"
}

rbs.core.get.DOCUMENT
{
    "path": "/examplepath"
}

rbs.core.request.LIST_COLLECTION
{
    "collection": "/examplecollection"
}
```
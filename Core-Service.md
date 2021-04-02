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


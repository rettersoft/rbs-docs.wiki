## Rbs Core Service

#### Service Manifest
```typescript
{
    interface IServiceManifestModel {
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
        lifeCycleEvents?: boolean // if you set this field to 'false' you miss the INTALL/UNINSTALL actions. default: true
    }

    interface ILinkItem {
        title: string
        url: string
    }

    interface IActions {
        sends: string[]
        receives: string[]
    }

    interface IPricing {
        action: string
        time?: number
        qty?: number
        tiers: ITierItem[]
    }

    interface ITierItem {
        qtyLimit?: number
        timeLimit?: number
        price: number
        currency: string
    }
}
```


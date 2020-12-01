***rbs.storage.request.PUT_IMAGE***

```
ImageConfig {
    projectId: string,
    data: string, // base64 
    contentType: string
    contentEncoding: string
    alias: string
    resizeConfigs: ResizeConfigItem[]
}

ResizeConfigItem {
    guid: string
    width: number
    height: number
    quality: number
}
```
## Rbs Storage Service

## Actions

* [rbs.storage.request.SAVE_IMAGE](#rbsstoragerequestsave_image)
* [rbs.storage.request.SAVE_IMAGE_WITH_CUSTOM_ID](#rbsstoragerequestsave_image_with_custom_id)
* [rbs.storage.request.SAVE_IMAGE_FROM_URL](#rbsstoragerequestsave_image_from_url)
* [rbs.storage.request.SAVE_FILE](#rbsstoragerequestsave_file)
* [rbs.storage.request.DELETE_IMAGE](#rbsstoragerequestdelete_image)
* [rbs.storage.request.DELETE_FILE](#rbsstoragerequestdelete_file)
* [rbs.storage.request.PERSIST_IMAGE](#rbsstoragerequestpersist_image)
* [rbs.storage.request.PERSIST_FILE](#rbsstoragerequestpersist_file)
* [rbs.storage.get.GET_IMAGE](#rbsstoragegetget_image)
* [rbs.storage.get.GET_FILE](#rbsstoragegetget_file)
* [rbs.storage.request.PUT_IMAGE](#rbsstoragerequestput_image)


### rbs.storage.request.DELETE_IMAGE
Delete specific image.
```javascript
Input: DeleteImageInputModel

DeleteImageInputModel {
    imageId: string; // required
}
```

### rbs.storage.request.DELETE_FILE
Delete specific file.
```javascript
Input: DeleteFileInputModel

DeleteFileInputModel {
    fileId: string; // required
}
```

### rbs.storage.request.PERSIST_IMAGE
Remove expire from a specific image.
```javascript
Input: PersistImage

PersistImage {
    imageId: string // required
}
```

### rbs.storage.request.PERSIST_FILE
Remove expire from a specific file.
```javascript
Input: PersistFile

PersistFile {
    fileId: string // required
}
```

### rbs.storage.request.SAVE_IMAGE
Put an image.
```javascript
Input: SaveImageConfig

SaveImageConfig {
    data: string, // base64 encoded string IsNotEmpty
    ttlInSeconds?: number // Min(0) Max(2592000) IsOptional set to '0' for persist
}
```

### rbs.storage.request.SAVE_IMAGE_WITH_CUSTOM_ID
Put an image with custom id.
```javascript
Input: SaveImageConfigWithCustomId

SaveImageConfigWithCustomId {
    id: string // regex: ^([A-Za-z0-9_-])+$ MaxLength: 128  MinLen: 1
    data: string, // base64 encoded string IsNotEmpty
    ttlInSeconds?: number // Min(0) Max(2592000) IsOptional set to '0' for persist
}
```

### rbs.storage.request.SAVE_IMAGE_FROM_URL
Downloads an image from internet and saves it. Returns its id.
```javascript
Input: SaveImageFromUrlConfig

SaveImageFromUrlConfig {
    url: string, // url of the image to save
    headers: Map<string, string>, // headers to add to the request
    ttlInSeconds?: number // Min(0) Max(2592000) IsOptional set to '0' for persist
}
```

### rbs.storage.get.GET_IMAGE
Get a specific image with the cache.
```javascript
Input: GetImageInputModel

GetImageInputModel {
    imageId: string; // required
    height?: number; // optional
    width?: number; // optional
    quality?: number; // 0-100
    contentType?: string; // optional, Content-Type Standart
    compressionLevel?: number; // 0-9 optional
    extract?: boolean; // optional
    dispose?: boolean; // optional for close downloadable
    fit?: GetImageFitEnum;
}

GetImageFitEnum {
    contain = 'contain',
    cover = 'cover',
    fill = 'fill',
    inside = 'inside',
    outside = 'outside',
}
```

### rbs.storage.request.SAVE_FILE
Put a file.
```javascript
Input: FileConfig

FileConfig {
    data: string, // base64 encoded string IsNotEmpty
    contentType: string // sample: application/pdf IsNotEmpty
    contentEncoding?: FileContentEncoding // IsOptional
    ttlInSeconds?: number // Min(0) Max(2592000) IsOptional set to '0' for persist
}

FileContentEncoding {
    gzip = 'gzip',
    compress = 'compress',
    deflate = 'deflate',
    br = 'br'
}
```

### rbs.storage.get.GET_FILE
Get a specific image with the cache.
```javascript
Input: GetFileInputModel

GetFileInputModel {
    fileId: string; // required
    extract?: boolean; // optional
}
```

### rbs.storage.request.PUT_IMAGE
Put an image type of jpeg, jpg, png with base64 enconding. Action payload is ImageConfig model. Your asset access link will be set to https://{rettermobilecdndomain}/{projectId}/{alias}/{resizeConfig.guid}
```javascript
Input: ImageConfig

ImageConfig {
    data: string, // base64 encoded string IsNotEmpty
        contentType: string // sample: image/png IsNotEmpty
    alias: string // MinLength(1) MaxLength(128) IsNotEmpty
    resizeConfigs: ResizeConfigItem[]
}

ResizeConfigItem {
    guid: string // MinLength(1) MaxLength(128) IsNotEmpty
    width: number // Min(1) Max(6144) IsNotEmpty
    height: number // Min(1) Max(6144) IsNotEmpty
    quality: number // Min(1) Max(100) IsNotEmpty
}

Output: {
    assets: string[]
}
```

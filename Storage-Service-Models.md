***rbs.storage.request.PUT_IMAGE***

```
ImageConfig {
    data: string, // base64 encoded string @IsNotEmpty()
    contentType: string // sample: image/png @IsNotEmpty()
    alias: string // @MinLength(1) @MaxLength(128) @IsNotEmpty()
    resizeConfigs: ResizeConfigItem[]
}

ResizeConfigItem {
    guid: string // @MinLength(1) @MaxLength(128) @IsNotEmpty() 
    width: number // @Min(1) @Max(6144) @IsNotEmpty() 
    height: number // @Min(1) @Max(6144) @IsNotEmpty() 
    quality: number // @Min(1) @Max(100) @IsNotEmpty() 
}
```

***rbs.storage.request.SAVE_FILE***
```
FileContentEncoding {
    gzip = 'gzip',
    compress = 'compress',
    deflate = 'deflate',
    br = 'br'
}
FileConfig {
    data: string, // base64 encoded string @IsNotEmpty()
    contentType: string // sample: application/pdf @IsNotEmpty()
    contentEncoding?: FileContentEncoding // @IsOptional()
    ttlInSeconds?: number // @Min(0) @Max(2592000) @IsOptional() set to '0' for persist
}
```

***rbs.storage.request.SAVE_IMAGE***
```
SaveImageConfig {
    data: string, // base64 encoded string @IsNotEmpty()
    ttlInSeconds?: number // @Min(0) @Max(2592000) @IsOptional() set to '0' for persist
}
```

***rbs.storage.request.PERSIST_FILE***
```
PersistFile {
    fileId: string
}
```


***rbs.storage.request.PERSIST_IMAGE***
```
PersistImage {
    imageId: string
}
```

***rbs.storage.get.GET_IMAGE***
```
GetImageInputModel {
    imageId: string;
    height?: number;
    width?: number;
    quality?: number; // 0-100
    contentType?: string;
    compressionLevel?: number; // 0-9
    fit?: GetImageFitEnum
}

GetImageFitEnum {
    contain = 'contain',
    cover = 'cover',
    fill = 'fill',
    inside = 'inside',
    outside = 'outside',
}
```

***rbs.storage.get.GET_FILE***
```
GetFileInputModel {
    fileId: string;
}
```

***rbs.storage.request.DELETE_FILE***
```
DeleteFileInputModel {
    fileId: string;
}
```

***rbs.storage.request.DELETE_IMAGE***
```
DeleteImageInputModel {
    imageId: string;
}
```
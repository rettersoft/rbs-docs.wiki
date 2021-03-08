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
FileConfig {
    data: string, // base64 encoded string @IsNotEmpty()
    contentType: string // sample: application/pdf @IsNotEmpty()
    ttlInSeconds?: number // @Min(0) @Max(2592000) @IsOptional()
}
```
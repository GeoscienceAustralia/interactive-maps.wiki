The minimum base configuration required to create a map is the following

```
{
    "id": "baseconfig",
    "datumProjection": "EPSG:102100",
    "displayProjection": "EPSG:4326",
    "initialExtent": [
        [100, 10],
        [176, -55]
    ],
    "baseMaps": [		
        {
             "slug": "World_Image_WMS"
        }
		
    ],
    "layerMaps": [      
    ]
}
```
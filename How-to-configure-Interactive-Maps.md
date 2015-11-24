## First level folder structure

![](https://github.com/GeoscienceAustralia/interactive-maps/blob/master/docs/imgs/config_first_level_folder_structure.png)

### Master layer and tool list

In src/main/webapp/config there are 2 master files master-layer-list.json and master-tool-list.json, these contain a full listing to be used in configuration files. Simple by adding the tool id or slug id for the layer.

### Site-Config.json

site-config.json lives at the root of the config directory. This is the main file for configuring the landing page of interactive-maps/index.html#/.

**title** – Title that appears at the top of the page  
**blurb** – Description that appears under the title    
Header Config  
**title** – Text that will appear in the header next to the logo.  



Themes  
**id** - unique id of the theme  
**title** - title which will appear under the below defined preview image  
**previewImageUrl** - url to the preview image  
**previewDescription** - description which appears under the title  
	
Sample config site-config.json
```
{
    "title": "Interactive Maps",
    "blurb": "Interactive Maps is a discovery and exploration view of Geoscience Australia's geospatial services. The following scientific and decision support themes have curated content comprised of maps and functions. Each map has queries and functions with linked access to OGC (Open Geospatial Consortium) web services and metadata. This system replaces MapConnect and AMSIS applications.",
    "headerConfig": {
        "title": "Applying geoscience to Australia's most important challenges"
    },
    "themes": [
        {
            "id": "hazards",
            "title": "Hazards",
            "previewImageUrl": "content/hazards/themePreview.png",
            "previewDescription": "Historically, bushfires, floods, earthquakes, landslides and cyclones have caused loss of life and significant damage to property and infrastructure."
        },
        {
            "id": "marine",
            "title": "Marine and Coastal",
            "previewImageUrl": "content/marine/themePreview.png",
            "previewDescription": "Information regarding Australia's coasts and estuaries, seabed mapping and Antarctica."
        }
    ]
}
```

The above site-config.json will generate the following homepage

![](https://github.com/GeoscienceAustralia/interactive-maps/blob/master/docs/imgs/config_example_home.png)

## Second level folder structure

![](https://github.com/GeoscienceAustralia/interactive-maps/blob/master/docs/imgs/config_second_level_folder_structure.png)

### App.json

The next config file that needs to be created is the app.json file.

**title** – Title that appears at the top of the page  
**id** - unique identifier of theme, this will match the theme id in site-config.json  
**blurb** – Description that appears under the title  
header Config  
**title** – Text that will appear in the header next to the logo  
**backgroundImageUrl** - url for the background image of the header  

maps - list of maps to be displayed  
**title** - title which will appear under the below defined preview image  
**tags** - this can be used to group categories together, the tags are defined below  
**id** - Unique id for the map  
**previewImageUrl** - url to the preview image  
**previewDescription** - description which appears under the title 
 
tags - list of tags to be displayed  
**id** - unique id which matches to the tags element in the above Maps object  
**description** - Description that appears under the title  
**title - Title** that will be displayed for the tag
	
Sample config app.json
```
{
    "id": "hazards",
    "title": "Australian Hazards",
    "blurb": "Historically, bushfires, floods, earthquakes, landslides and cyclones have caused loss of life and significant damage to property and infrastructure. The Australian continent has severe weather can range from isolated thunderstorms to intense low pressure systems affecting thousands of square kilometres. Large scale deep low pressure systems cause widespread flash flooding and gale to storm force winds extending over 400 to 1,000 square kilometres. Earthquakes in Australia are usually caused by movements along faults as a result of compression in the Earth's crust.",
    "headerConfig": {
        "title": "Applying geoscience to Australia's most important challenges"
    },
    "maps": [
        {
            "id": "windhazards",
            "title": "Cyclone Wind Hazards",
            "previewImageUrl": "content/hazards/windhazards/mapPreview.png",
            "previewDescription": "Tropical cyclone wind hazard web map service, containing the 2015 benchmark hazard map as a raster."
        },
		{
            "id": "earthquakehazards",
            "title": "Earthquake Hazards",
            "previewImageUrl": "content/hazards/earthquakehazards/mapPreview.png",
            "previewDescription": "Earthquake hazard web map service created by Geoscience Australia. The service contains the 2013 Earthquake Hazard map, as a raster and contours."
        },
        {
            "title": "Sentinel Hotspots",
            "tags": "Other",
            "previewImageUrl": "content/hazards/sentinel.png",
            "previewDescription": "Sentinel is a national bushfire monitoring system that provides timely information about hotspots to emergency service managers across Australia. The mapping system allows users to identify fire locations with a potential risk to communities and property.",
            "applicationUrl": "http://sentinel.ga.gov.au/#/announcement?utm_source=promotion&utm_medium=homepage&utm_content=Sentinel&utm_campaign=Online-Tools"
        },
        {
            "title": "Recent Earthquakes",
            "tags": "Other",
            "previewImageUrl": "content/hazards/recentearthquakes.png",
            "previewDescription": "Earthquakes are one of the natural hazards which Geoscience Australia monitors and assesses in order to inform risk mitigation and emergency management activities.",
            "applicationUrl": "http://www.ga.gov.au/earthquakes/"
        }
    ],
    "tags": [
        {
            "id": "Other",
            "description": "Relevant hazard mapping applications.",
            "title": "Related Applications"
        }
    ]
}
```

The above app.json will generate the following homepage

![](https://github.com/GeoscienceAustralia/interactive-maps/blob/master/docs/imgs/config_example_hazards.png)

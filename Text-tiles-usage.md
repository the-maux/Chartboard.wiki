<div>
<img align="right" src="https://github.com/the-maux/Chartboard/raw/develop/src/chartboard/docs/ressources/logo-chartboard.svg" width="300" height="200" />

### Overview 

- [Text tile](#Text)
- [Just Value tile](#JustValue)
- [Simple Percentage](#SimplePercentage)
- [Big Value](#BigValue)
- [Listing](#Listing)
</div>

-----------

## Text 
Simple text-tile designated to display... (surprise!) text.

<img align="left" src="https://raw.githubusercontent.com/the-maux/chartboard/develop/src/chartboard/docs/ressources/text_ex.png" width="300" height="200" />
    
``` json
{
  "id": "text_ex",
  "tile_template": "text",
  "data": {
    "text": "<text to display>",
  }
} 
```
|     Name           |     Definition                                                                         |
| ------------------ | -------------------------------------------------------------------------------------- |
|  text              |  text to display on the tile (required)                                                |
---------------------------------
## JustValue 

Tile for displaying single, short information with a possibility to change its background color.

<img align="left" src="https://raw.githubusercontent.com/the-maux/chartboard/develop/src/chartboard/docs/ressources/justvalue_ex.png" width="400" height="300" />

``` json
{
  "id": "jv_ex",
  "tile_template": "just_value",
  "data": {
    "title": "<title>",
    "description": "<description>",
    "just-value": "<value>"
  },
  "meta": {
    "big_value_color": "<color>",
    "fading_background": <BOOLEAN>
  }
} 
```
|     Name           |     Definition                                                                         |
| ------------------ | -------------------------------------------------------------------------------------- |
|  title             |  add title to the tile (required)                                                      |
|  description       |  add subtitle (optional)                                                               |
|  just-value        |  Value to be displayed on the tile, with optionally colored background.                |
|  big_value_color   |  Colored background.                                                                   |
|  fading_background |  Turns on/off background fading for background (may be useful for  alerts etc.).       |
---------------------------------
## SimplePercentage 

Tile displaying three arbitrary values (with labels) -   
one bigger (“main” value) and two smaller (at the bottom-left and bottom-right of the tile).  
It is possible to change background color for the main value.  

<img align="left" src="https://raw.githubusercontent.com/the-maux/chartboard/develop/src/chartboard/docs/ressources/percentage_ex.png" width="400" height="300" />

``` json
{
  "id": "sp_ex",
  "tile_template": "simple_percentage",
  "data": {
    "title": "<title>",
    "big_value": "<value>",
    "subtitle": "<subtitle>",
    "right_label": "<title label>",
    "right_value": "<label value>",
    "left_label": "<title label>",
    "left_value": "<label value>"
  },
  "meta": {
    "big_value_color": "<color>",
    "fading_background": <BOOLEAN>
  }
} 
```
|     Name           |     Definition                                                                         |
| ------------------ | -------------------------------------------------------------------------------------- |
|  title             |  add title to the tile (required)                                                      |
|  description       |  add subtitle (optional)                                                               |
|  big_value         |  Main value, which treated as a string, so it can contain symbols like % etc.          |
|  right_label       |  Labels for above values.                                                              |
|  right_value       |  Smaller, bottom-left and bottom-right values.                                         |
|  left_label        |  Labels for above values.                                                              |  
|  left_value        |  Smaller, bottom-left and bottom-right values.                                         |
|  big_value_color   |  Colored background.                                                                   |
|  fading_background |  Turns on/off background fading for background (may be useful for  alerts etc.).       |
---------------------------------
## BigValue 

This is a variation of simple_percentage tile. 
It has slightly different footer (four possible values instead of just two;  
Values are displayed on the right side of the label instead of below),   
and the main value (big_value) is little bit bigger.  

<img align="left" src="https://raw.githubusercontent.com/the-maux/chartboard/develop/src/chartboard/docs/ressources/big_value_ex.gif"  />

``` json
{
  "id": "bv_ex",
  "tile_template": "big_value",
  "data": {
    "title": "Sensors title",
    "big-value": 219,
    "lower-left-label": "<title label>",
    "upper-left-label": "<title label>",
    "upper-right-label": "<title label>",
    "lower-right-label": "<title label>",
    "description": "<description>",
    "upper-left-value": "<label value>",
    "lower-left-value": "<label value>",
    "upper-right-value": "<label value>",
    "lower-right-value": "<label value>"
  },
  "meta": {
    "big_value_color": "<color>",
    "fading_background": <BOOLEAN>
  }
} 
```

|     Name                 |     Definition                                                                   |
| ------------------------ | -------------------------------------------------------------------------------- |
|  title                   |  add title to the tile (required)                                                |
|  description             |  add subtitle (optional)                                                         |
|  big-value               |  Value to be displayed on the tile, with optionally colored background.          |
|  lower/upper-left-value  |  Smaller, bottom-left and bottom-right values.                                   |
|  lower/upper-left-label  |  Labels for above values.                                                        |
|  lower/upper-right-value |  Smaller, bottom-left and bottom-right values.                                   |
|  lower/upper-right-label |  Labels for above values.                                                        |
|  big_value_color         |  Colored background.                                                             |
|  fading_background       |  Turns on/off background fading for background (may be useful for  alerts etc.). |
---------------------------------
## Listing 

Very simple tile for displaying list of entries (up to seven) of arbitrary content.   
For more sophisticated needs there is a fancy_listing tile.

<img align="left" src="https://raw.githubusercontent.com/the-maux/chartboard/develop/src/chartboard/docs/ressources/listing_ex.png" width="350" height="250"/>

``` json
{
  "id": "listing_ex",
  "tile_template": "listing",
  "data": {
    "items": [
      "Leader: 4",
      "Product Owner: 1",
      "Scrum Master: 1",
      "Developer: 4"
    ]
  }
} 
```
|     Name           |     Definition                                                                         |
| ------------------ | -------------------------------------------------------------------------------------- |
|  items             |  array of strings to display as list                                                   |
![](https://github.com/the-maux/Chartboard/raw/develop/src/chartboard/docs/ressources/logo-chartboard.svg)  

The Json dump of a custom tile look like this in redis:
``` json
{
  "data": {
    "text": "PUT_YOUR_HTML here"
  },
  "id": "custom_ex",
  "tile_template": "custom",
} 
```
And you fill the data.text with some html like this one
``` html
    <div class="grid">
        <img src="https://dummyimage.com/824x600/1FD0C0/fff&text=%20" class="l" id="coco" alt="app">
    </div>
```
Chartboard already load the ChartJs dependency (with Bootstrap, Flexbox & Jquery), so you can use it in your custom tile

See the exemple in the [custom sensors](https://github.com/the-maux/Chartboard/blob/wip/src/sensors/sensors22_custom.py)  to play with it :+1: 
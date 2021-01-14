<div>
<img align="right" src="https://github.com/the-maux/Chartboard/raw/develop/src/chartboard/docs/ressources/logo-chartboard.svg" width="300" height="200" />

### Overview 

- [System configuration]()
- [Dashboard configuration]()
- [Tiles rotation]()
- [Sample layout]()
- [weight support]()
- [Multiple dashboards]()
- [Rotating dashboards]()
</div>

-----------

### System Configuration

##### The config(s) file(s) path can be define in two way:
* [**chartboard dir**]/src/chartboard/app/Config/
* by variable environment **TIPBOARD_DIRECTORY**

##### by default there is 2 dashboard config file defines in [TIPBOARD_DIRECTORY] variable:  
* `src/chartboard/app/Config/dev_layout`  
* `src/chartboard/app/Config/layout_config`  

#### Default dashboard
The name of the default dashboard is defined with the var **LAYOUT_CONFIG** in properties.json  

There are many exemples of dashboard config in github repository

-----------

### Dashboard configuration

The layout of tiles in a dashboard is defined by **``layout_config.yaml``** file.  
The file is in the `YAML <http://yaml.org>` format,   
the description of which is beyond the scope of this manual.  
However, it is worth indicating that YAML has certain format requirements  
**indentation should have a unified structure** (be a multiplication of a number, e.g. 4),  
when creating indentations **spaces should not be mixed with tabs**.  

Below you can find a list of options that can be saved in the file.  
Indentations indicate the position of a given option in the configuration  
_(e.g.**``details``** are superior to **``page_title``**)_.

``` yaml
  details:
      page_tile: [TITLE]
  layout:
      - row:
          - col:
              tile_template: [TILE_TEMPLATE]
              tile_id: [TILE_ID]
              title: [TITLE OF TILE]
```

| Yaml Object | Definition | 
| -------- | -------- |
|  details    | A section that contains additional configuration parameters; for the time being it is only **page_title**; depending on his needs, the users add other elements.     | 
| page_title | A section that defines the title of a page to appear in the web browser after entering the dashboard. |
|layout | A section that contains a proper configuration of the tile layout. |
| row | Defines a row height; a sum of Xs should equal Y. |
| col | Similar to above but concerns a column width in a given row. Y is the total number of columns. X is the number of columns used by a particular tile. e.g. ``col_1_of_4`` describes a one column wide tile in a four column layout. ``col_3_of_4`` describes a three column wide tile in a four column layout. |
| tile_template |The name of a tile template to be displayed (e.g.  ``pie_chart``, ``line_chart``, ``cumulative_flow``) |
| tile_id | A tile identifier in a HTML document and key identifier in Redis. |
| title | A title to be displayed in the upper part of the tile. |

The method of using **row_X_of_Y** and **col_X_of_Y** has been presented in the  
examples below. If you want to see how it's done "from the kitchen", and you  
have some basic knowledge of CSS styling, have a look [here](https://github.com/allegro/chartboard/blob/develop/chartboard/static/css/layout.css)  

```
   If you want to present a lot of data on your dashboard, consider dividing
   all your tiles into two (or more) separate dashboards. Tiles offer a limited
   capacity and if you "feed" them with too much data (e.g. long lines of
   text), it is possible the dashboard will get broken.
```

### Setting tiles' rotation


One of the most useful functions is defining tiles to rotate. In a single  
container (i.e. in one of the fields indicated by **col_X_of_Y** and **row_X_of_Y**),  
To achieve that:  
* add the **flip-time-xx** class, where **xx** interval in seconds;
* add tile to the container.

The example below presents a container with two tiles (one of the **empty** type,  
the other of the **text** type) to rotate every 2 seconds (**flip-time-2**).

``` yaml
  layout:
    - row:
      - col flip-time-2:
        - tile_template: empty
          tile_id: empty
          title: Empty Tile 2

        - tile_template: text
          tile_id: text
          title: Empty Tile
```
The rotation will start with the ``empty`` type tile

### Sample layout

Let's assume we want to define a layout as on the scheme below  
_division into 2 equal rows_  
_with the upper one divided into 4 columns_  
_and the lower one divided into 3 columns_  

```
  +-------+--------+--------+-------+
  |       |        |        |       |
  |       |        |        |       |
  |       |        |        |       |
  |       |        |        |       |
  +-------+--+-----+----+---+-------+
  |          |          |           |
  |          |          |           |
  |          |          |           |
  |          |          |           |
  +----------+----------+-----------+
```

Its corresponding configuration file should look as follows  
_(for brevity, I will present only the **``layout``** section, etc.)_

``` yaml
  layout:
      row:
          col:
          col:
          col:
          col:
      row:
          col:
          col:
          col:
```          

### Advanced layout with weight support

Suppose we want a single tile to take up multiple columns, as shown below::

```
  +-------+--------+--------+-------+
  |       |        |                |
  |       |        |                |
  +-------+--+-----+----+---+-------+
  |          |          |           |
  |          |          |           |
  |          |          |           |
  |          |          |           |
  +----------+----------+-----------+
```

its corresponding configuration file should look as follows  
_(for brevity, only the **``layout``** section is present)_
``` yaml
  layout:
      row weight-1:
          col:
          col weight-1:
          col weight-3:
      row weight-2:
          col:
          col:
          col:

```

If no weight is explicit, than default (weight-1) is apply

### Multiple dashboards per application's instance

It is possible to define multiple dashboards per application's instance.  
In order to achieve that, you need to create separate layout config files (one by dashboard)  
With that, your dashboards will be available at  

  http://localhost:7272/*<name_of_layout_config_file>*

Having two layout config files **``my_first_dash.yaml``** and **``my_second_dash.yaml``**,  
can be accessed via
  
  http://localhost:7272/my_first_dash  
  http://localhost:7272/my_second_dash

### Rotating dashboards

If you have defined several dashboards (as described above), you may want to
rotate (flip) them periodically. If you are unsure what that means, think of
extensions like Revolver (Chrome) or Tab Slideshow (Firefox).

To achieve that, you need:  
* at least two dashboards (well, that's kind of obvious)  
* in **``properties.json``** add the variable **FLIPBOARD_INTERVAL**  

The above solution will make all your dashboards rotate - if you want to limit
this behavior and rotate only certain dashboards, just add another parameter
**``FLIPBOARD_SEQUENCE``** which is just a list of dashboard names that should be
taken into account, e.g.

  FLIPBOARD_SEQUENCE = ['**my_first_dashboard**', '**my_third_dashboard**']

### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

###




A horizontal table will include a row for each record of a dataset.  The fields must be fields of the records in the state.

![](https://s3.amazonaws.com/mapboard-images/HorizontalTable/MapOverlayExample.jpg)

options:

|option|description or example|
|---|---|
|marker||
|style||
|hoverStyle||

style:

|slot|description or example|
|---|---|
|fa||
|prefix||
|size||
|radius||
|fillColor||
|color||
|weight||
|opacity||
|fillOpacity||

hoverStyle: Inherited from style.



### In a Mapboard config file

Example:

```
  mapOverlay: {
    marker: 'vector',
    style: {
      fa: 'bicycle',
      prefix: 'fas',
      size: 2,
      radius: 6,
      fillColor: 'red',
      // fillColor: '#ff3f3f',
      color: '#ff0000',
      weight: 1,
      opacity: 1,
      fillOpacity: 1.0
    },
    hoverStyle: {
      fa: 'bicycle',
      prefix: 'fas',
      size: 3,
      radius: 6,
      fillColor: 'orange',
      color: '#ff0000',
      weight: 1,
      opacity: 1,
      fillOpacity: 1.0
    }
  },

  ```

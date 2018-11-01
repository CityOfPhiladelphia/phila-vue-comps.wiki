### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

###




A horizontal table will include a row for each record of a dataset.  The fields must be fields of the records in the state.

![](https://s3.amazonaws.com/mapboard-images/HorizontalTable/MapOverlayExample.jpg)

options:

|option|description or example|
|---|---|
|topicKey||
|id||
|limit||
|dataSources|an optional array array of dataSources that the table will wait for for rendering|
|defaultIncrement||
|showAllRowsOnFirstClick||
|showOnlyIfData||
|fields||
|sort||
|externalLink|[External Links](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Topic)|
|mapOverlay|[Map Overlay Docs](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/HorizontalTable/MapOverlay)|


slots:

|slot|description or example|
|---|---|
|title||
|items||

NOTE: externalLink should be a slot, not an option because it requires calling "evaluateSlot"

### In a Mapboard config file

Example:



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

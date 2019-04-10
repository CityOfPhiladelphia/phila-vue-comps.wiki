### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Layerboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/layerboard/wiki/Layerboard-Topic-Panel)

### Checkbox Set
![](https://s3.amazonaws.com/layerboard-images/checkbox-set.JPG)

|option|definition|
|---|---|
|topicLayers|an array of layers from the webmap included in the project|
|defaultTopicLayers|an array of layers that you want to automatically be checked|

Example:

    {
      type: 'checkbox-set',
      options: {
        topicLayers: [
          'Current Lane Closures',
          'Future Lane Closures',
        ],
        defaultTopicLayers: [
          'Current Lane Closures'
        ],
      }
    }

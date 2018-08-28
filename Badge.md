### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Badge
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Badge.JPG)

Example:

    {
      type: 'badge',
      options: {
        titleBackground: '#58c04d'
      },
      slots: {
        title: 'Base District',
        value: function(state) {
          return state.geocode.data.properties.zoning;
        },
        description: function(state) {
          var code = state.geocode.data.properties.zoning;
          return ZONING_CODE_MAP[code];
        },
      }
    }

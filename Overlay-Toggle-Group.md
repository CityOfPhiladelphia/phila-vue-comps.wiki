### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)

### Overlay Toggle Group

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/OverlayToggleGroup.JPG)

Example:

        {
          type: 'overlay-toggle-group',
          options: {
            getKey: function(item) {
              return item.properties.RECMAP;
            },
          },
          slots: {
            title: 'Registry Maps',
            items: function(state) {
              return state.sources.regmaps.data;
            }
          }
        }

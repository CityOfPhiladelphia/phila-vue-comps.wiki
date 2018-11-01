### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Horizontal and Vertical Tables


Example:

```
slots: {
  fields: [
    {
      label: 'Water at this address drains into:',
      value: function(state) {
        return '<a href="http://www.phillywatersheds.org/your_watershed/find_your_watershed" \
        target ="_blank">'+ state.sources.watersheds.data[0].properties.WATERSHED_NAME +'</a>'
      }
    },
  ],
}

  ```

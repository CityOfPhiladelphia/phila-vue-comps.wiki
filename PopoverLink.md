### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Popover Link

A Popover Link can be added anywhere (inside of other components, inside of table cells, etc.).  When clicked, they will cause a [Popover](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Popover) to open.

Example:

    {
      type: 'PopoverLink',
      options: {
        height: '92%',
        customStyle: { 'color': 'white', 'border-bottom': '0px' },
        components: [
          {
            type: 'about'
          }
        ]
      },
      slots: {
        shouldShowValue: false,
        value: 'Help'
      }
    },
### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### ButtonComp
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/ButtonComp.JPG)

Puts a button on the page.

Example:

    {
      type: 'division',
      options: {
        class: 'small-5',
        style: 'display: inline-block; text-align: center; vertical-align: middle;',
        components: [
          {
            type: 'button-comp',
            options: {
              class: 'full-width',
            },
            slots: {
              text:'Pay Now'
            }
          },
        ]
      },
    },

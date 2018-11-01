### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### ExternalLink



Example:

```
externalLink: {
  forceShow: true,
  action: function() {
    return 'See a list of all RCOs in the city [PDF]';
  },
  name: '',
  href: function(state) {
    return '//www.phila.gov/CityPlanning/projectreviews/RCO%20Related/List_of_RCOs.pdf';
  }
}

```

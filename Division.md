### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Division (div)
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Division.JPG)

Using the component "Division" simply means placing a `<div>` on the page.  You can use this to for helping to place other components.

You can control the `<div>` style using a style option.

Example:

    {
      type: 'callout',
      options: {
        components: [
          {
            type: 'division',
            options: {
              class: 'small-5',
              style: 'display: inline-block; text-align: center; vertical-align: middle; border-style: dotted; border-width: 1px',
              components: [
                {

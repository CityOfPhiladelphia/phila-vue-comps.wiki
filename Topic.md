### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Topic

Topics are a division of the app that holds a [TopicComponentGroup](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/TopicComponentGroup), which is all of the components that are included in that division.

A set of "closed" Topics look like this:

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Topic_01.JPG)

An "open" Topic looks like this:

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Topic_02.JPG)

In a [Mapboard](https://github.com/CityOfPhiladelphia/mapboard/wiki)-based app, Topics are written into a config, as in this description of a [Topics Configuration](https://github.com/CityOfPhiladelphia/mapboard/wiki/topics).

These Topics are then created for each topic in the config, when you include a [TopicSet](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/TopicSet) component in your [main.js](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js):

    components: [
      {
        type: 'topic-set',
        options: {
          defaultTopic: 'property'
        }
      },
    ],

The components that you put into the config will be created/mounted when the topic is opened.

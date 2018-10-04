### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### TopicSet

A TopicSet is a set of [Topics](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Topic).

A set of "closed" Topics looks like this:

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Topic_01.JPG)

An "open" Topic looks like this:

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Topic_02.JPG)

A [Mapboard](https://github.com/CityOfPhiladelphia/mapboard/wiki)-based app does not include a TopicSet automatically.  To include Topics, the following example code is put into the [main.js](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

    components: [
      {
        type: 'topic-set',
        options: {
          defaultTopic: 'property'
        }
      },
    ],

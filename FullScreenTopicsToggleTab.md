### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### FullScreenTopicsToggleTab

Used to close the map temporarily.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/Toggles.JPG)

### In a Vue template

    <full-screen-topics-toggle-tab v-once
                                   v-if="!this.fullScreenTopicsOnly"
    />

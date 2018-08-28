### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)

### FullScreenTopicsToggleTab

Used to close the map temporarily.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/Toggles.JPG)

### In a Vue template

    <full-screen-topics-toggle-tab v-once
                                   v-if="!this.fullScreenTopicsOnly"
    />

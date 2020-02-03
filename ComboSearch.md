### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### ComboSearch

A phila-vue-comps ComboSearch is an input that allows you to submit different inputs to different app functions.

![](https://mapboard-images.s3.amazonaws.com/TopicPanel/ComboSearch_02.JPG)
![](https://mapboard-images.s3.amazonaws.com/TopicPanel/ComboSearch_01.JPG)

### In a Vue template

This is how a ComboSearch component is placed in an application:

    <combo-search
      :dropdown="dropdownData"
      :search-string="searchString"
      :dropdown-selected="dropdownSelected"
      @trigger-combo-search="comboSearchTriggered"
      @trigger-clear-search="clearSearchTriggered"
      @trigger-search-category-change="comboSearchCategoryChange"
    />


### Data

The example above uses variables for "dropdownData", "searchString", and "dropdownSelected".  Those variables can be defined in the "data" of the vue component that includes the ComboSearch.

    data() {
      return {
        dropdownData: {
          address: {
            text: 'Address',
            data: null,
          },
          keyword: {
            text: 'Keyword',
            data: null,
          },
        },
        searchString: '',
        dropdownSelected: '',
      }
    }

### Events

|event|recommended datafetch tasks|
|---|---|
|trigger-combo-search|submits the current typed-out value|
|trigger-clear-search|clears the current typed-out value|
|trigger-search-category-change|changes the category|

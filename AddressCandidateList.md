### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)

### Address Input
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/AddressCandidateList.JPG)

Example:

    <address-input class="address-input-class">
      <address-candidate-list v-if="this.addressAutocompleteEnabled"
                              class="address-candidates-class"
                              slot="address-candidates-slot"
      />
    />

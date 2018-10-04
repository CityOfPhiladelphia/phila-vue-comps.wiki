### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### TopicComponent

NOTE: this component type should be renamed now that we have made being included in a topic optional for any component. This is [issue 5](https://github.com/CityOfPhiladelphia/phila-vue-comps/issues/5).

All components have the mixin "TopicComponent" which adds a set of props to each of them:

* slots
* options
* item

It also adds the function evaluateSlot() to each component in the library.

By mixing this into all components, all templates, functions, computeds, and other things in the components can fairly uniformly be written to use these props and the evaluateSlot() function.

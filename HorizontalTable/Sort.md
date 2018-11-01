### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Horizontal Table


Sort:

|paramater|description or example|
|---|---|
|getValue| Should return the value to sort on|
|order| 'acs' or 'decs'|


Example:

```

sort: {
  getValue: function(item) {
    return item.distance;
  },
  order: 'asc'
},

```

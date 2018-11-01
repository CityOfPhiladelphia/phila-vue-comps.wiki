
### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Horizontal Table

|option|description or example|
|---|---|
|type||
|getValue||
|label||
|values||


Values:

|parameter|description or example|
|---|---|
|label||
|value||
|unit||
|direction||


```
filters: [
  {
    type: 'time',
    getValue: function(item) {
      return item.requested_datetime;
    },
    label: 'From the last',
    values: [
      {
        label: '30 days',
        value: '30',
        unit: 'days',
        direction: 'subtract',
      },
      {
        label: '90 days',
        value: '90',
        unit: 'days',
        direction: 'subtract',
      },
      {
        label: 'year',
        value: '1',
        unit: 'years',
        direction: 'subtract',
      }
    ]
  }
]

```

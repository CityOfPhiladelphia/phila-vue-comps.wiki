### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Horizontal Table

A horizontal table will include a row for each record of a dataset.  The fields must be fields of the records in the state.

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/horizontalTable_2.JPG)

options:

|option|description or example|
|---|---|
|topicKey||
|id||
|limit|_Numeric_ Note: Must be used with sort to limit by order. Otherwise results will be random.|
|dataSources|an optional array array of dataSources that the table will wait for for rendering|
|defaultIncrement||
|showAllRowsOnFirstClick||
|showOnlyIfData||
|fields|[Fields](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Fields) (property within 'slots')|
|filters|[Filters](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Filters)|
|sort|[Sort](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Sort)|
|externalLink|[External Links](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/ExternalLink)|
|mapOverlay|[Map Overlay Docs](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/MapOverlay)|


slots:

|slot|description or example|
|---|---|
|title||
|items||

NOTE: externalLink should be a slot, not an option because it requires calling "evaluateSlot"

### The "get-more-records" Event

There is a function in [@philly/vue-datafetch](https://www.npmjs.com/package/@philly/vue-datafetch) which can be called by any component which uses the HorizontalTable component:

    getMoreRecords(value) {
      this.$controller.getMoreRecords(value);
    }

### In a Mapboard config file

Example:

    {
      type: 'horizontal-table',
      options: {
        topicKey: 'permits',
        id: 'liPermits',
        limit: 5,
        fields: [
          {
            label: 'Date',
            value: function(state, item){
              return item.permitissuedate
            },
            nullValue: 'no date available',
            transforms: [
              'date'
            ]
          },
          {
            label: 'ID',
            value: function(state, item){
              return "<a target='_blank' href='//li.phila.gov/#details?entity=permits&eid="+item.permitnumber+"&key="+item.addresskey+"&address="+item.address+"'>"+item.permitnumber+" <i class='fa fa-external-link'></i></a>"
            }
          },
          {
            label: 'Description',
            value: function(state, item){
              return item.permitdescription
            }
          },
          {
            label: 'Status',
            value: function(state, item){
              return item.status
            }
          },
        ],
        sort: {
          // this should return the val to sort on
          getValue: function(item) {
            return item.permitissuedate;
          },
          // asc or desc
          order: 'desc'
        },
        externalLink: {
          action: function(count) {
            return 'See ' + count + ' older permits at L&I Property History';
          },
          name: 'L&I Property History',
          href: function(state) {
            var address = state.geocode.data.properties.street_address;
            var addressEncoded = encodeURIComponent(address);
            return '//li.phila.gov/#summary?address=' + addressEncoded;
          }
        }
      },
      slots: {
        title: 'Permits',
        items: function(state) {
          var data = state.sources['liPermits'].data.rows;
          var rows = data.map(function(row){
            var itemRow = row;
            return itemRow;
          });
          return rows;
        },
      },
    }

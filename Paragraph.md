### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
### [Back to Mapboard Topic Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Topic-Panel)

### Paragraph (p)
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Paragraph.JPG)

Using the component "Paragraph" simply means placing a `<p>` on the page.

You can control the `<p>` style using a style option.

If you want to use other tags such as `<h4>` or `<b>` inside of the paragraph, they can be added
to the text in the slot - UNLESS you are using a transform on the value.  IF SO, add the
tags you want to use as an array to the parameter "additionalTags" inside of slots.

Example:

    {
      type: 'division',
      options: {
        class: 'small-5',
        style: 'display: inline-block; text-align: center; vertical-align: middle;',
        components: [
          {
            type: 'paragraph',
            options: {
              style: 'border-style: dashed',
            },
            slots: {
              text:'<h4>Balance Due</h4>'
            }
          },
          {
            type: 'paragraph',
            options: {
              style: 'border-style: dashed',
            },
            slots: {
              text: function(state) {
                if (state.sources.realEstateTaxDelinquencies.data.rows.length) {
                  return state.sources.realEstateTaxDelinquencies.data.rows[0].total_due;
                } else {
                  return '0';
                }
              },
              additionalTags: ['b', 'h2'],
              transforms: [
                'currency'
              ]
            }
          }
        ]
      },

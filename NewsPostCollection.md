## Attributes

* `news`: Array of [NewsPost](https://github.com/Tch1b0/dsbmobile.js/wiki/NewsPost)

## Methods

* `.findByTitle(title: string)` -> Array of [NewsPost](https://github.com/Tch1b0/dsbmobile.js/wiki/NewsPost) <br>
Get `NewsPost` that match the `title`

* `.findByDate(date: Date)` -> Array of [NewsPost](https://github.com/Tch1b0/dsbmobile.js/wiki/NewsPost) <br>
Get `NewsPost` that match the `date`

* `.findByDetail(detail: string)` -> Array of [NewsPost](https://github.com/Tch1b0/dsbmobile.js/wiki/NewsPost) <br>
Get `NewsPost` that match the `detail`

* `.toJSON()` -> object <br>
Returns a `NewsPostCollection` object as a `JSON` representation

* `.fromJSON(data: object)` -> NewsPostCollection instance <br>
Create a new `NewsPostCollection` instance from the `JSON` data
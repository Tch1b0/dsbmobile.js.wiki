## Attributes

* `posts`: Array of [DocumentPost](https://github.com/Tch1b0/dsbmobile.js/wiki/DocumentPost)

## Methods

* `.findByTitle(title: string)` -> Array of [DocumentPost](https://github.com/Tch1b0/dsbmobile.js/wiki/DocumentPost) <br>
Get `DocumentPost`s that match the `title`
<br>

* `.findById(id: string)` -> Array of [DocumentPost](https://github.com/Tch1b0/dsbmobile.js/wiki/DocumentPost) <br>
Get `DocumentPost`s that match the `id`
<br>

* `.findByDate(date: Date)` -> Array of [DocumentPost](https://github.com/Tch1b0/dsbmobile.js/wiki/DocumentPost) <br>
Get `DocumentPost`s that match the `date`
<br>

* `.findByUrl(url: string)` -> Array of [DocumentPost](https://github.com/Tch1b0/dsbmobile.js/wiki/DocumentPost) <br>
Get `DocumentPost`s that match the `url`
<br>

* `.findByPreview(previewUrl: string)` -> Array of [DocumentPost](https://github.com/Tch1b0/dsbmobile.js/wiki/DocumentPost) <br>
Get `DocumentPost`s that match the `previewUrl`
<br>

* `.toJSON()` -> object <br>
Returns the `DocumentPostCollection` object as a `JSON` object. <br>
<br>

* `.fromJSON(data: object)` -> DocumentPostCollection instance <br>
Creates a new `DocumentPostCollection` object from the `JSON` data
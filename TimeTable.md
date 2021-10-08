## Attributes

* `entries`: Array of  [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry)

## Methods

* `.findByClassName(className: string)` -> Array of [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry) <br>
Get all Entries where `className` matches
<br>

* `.findByRoom(roomName: string)` -> Array of [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry) <br>
Get all Entries where `roomName` matches
<br>

* `.findBySubjectShort(subject: string)` -> Array of [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry) <br>
Get all Entries where `subject` matches (`subject` is the **short** form of the subject, so for e.g. not _"English"_ but _"E"_)
<br>

* `.findBySubjectLong(subject: string)` -> Array of [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry) <br>
Get all Entries where `subject` matches (`subject` is the **long** form of the subject, so for e.g. not _"E"_ but _"English"_)
<br>

* `.toJSON()` -> object <br>
Returns a `TimeTable` object as a `JSON` representation
<br>

* `.fromJSON(data: object)` -> TimeTable instance <br>
Create a new TimeTable instance from the `JSON` data
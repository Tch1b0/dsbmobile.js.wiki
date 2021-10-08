## Create an instance
To create a `TimeTable` instance **containing your current timetable**, you need to call the `.getTimetable()` function in your [Dsbmobile](https://github.com/Tch1b0/dsbmobile.js/wiki/Dsbmobile) instance

## Attributes

* `entries`: Array of  [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry)

## Methods

* `.findByClassName(className: string)` -> Array of [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry) <br>
Get all Entries where `className` matches

* `.findByRoom(roomName: string)` -> Array of [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry) <br>
Get all Entries where `roomName` matches

* `.findBySubjectShort(subject: string)` -> Array of [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry) <br>
Get all Entries where `subject` matches (`subject` is the **short** form of the subject, so for e.g. not _"English"_ but _"E"_)

* `.findBySubjectLong(subject: string)` -> Array of [Entry](https://github.com/Tch1b0/dsbmobile.js/wiki/Entry) <br>
Get all Entries where `subject` matches (`subject` is the **long** form of the subject, so for e.g. not _"E"_ but _"English"_)

* `.toJSON()` -> object <br>
Returns a `TimeTable` object as a `JSON` representation

* `.fromJSON(data: object)` -> TimeTable instance <br>
Create a new TimeTable instance from the `JSON` data
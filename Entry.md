## Attributes

* `date`: Date
* `day`: string
* `className`: string
* `period`: number
* `type`: string
* `oldSubject`: string
* `newSubject`: string
* `oldRoom`: string
* `newRoom`: string
* `description`: string

* `longOldSubject` <br>
The long version of the `oldSubject` attribute

* `longNewSubject` <br>
The long version of the `newSubject` attribute

## Methods

* `.realTime` -> Date <br>
Calculates the `period` attribute to real time
<br>

* `.exactDateAndTime` -> Date <br>
The exact year, month, day, hour and minute when it takes place
<br>

* `.toJSON()` -> object <br>
Returns a `Entry` object as a `JSON` representation
<br>

* `.fromJSON(data: object)` -> TimeTable instance <br>
Create a new `Entry` instance from the `JSON` data
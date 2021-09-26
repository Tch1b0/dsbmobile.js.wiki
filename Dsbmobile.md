## Create an instance
```js
var dsb = new Dsbmobile("<username>", "<password>");
```
```
-> <Dsbmobile instance>
```
After the Object is created, it **asynchronously** fetches its token. <br>
But you are also able to **fetch it on your own**, so you don't have to trust it's fetched when you want to access it:
```js
await dsb.fetchToken();
```
<br>

You can create a `Dsmobile` instance, with a certain API URL like this:
```js
var dsb = new Dsbmobile("<username>", "<password>", "<api-url>")
```

<br>

And with its token, so it doesn't have to be fetched:
```js
var dsb = new Dsbmobile("<username>", "<password>", "<api-url>", "<token>");
```

## Functions
`.fetchToken()`: <br>
**Asynchronously** fetch your API token by your `username` and `password`. <br>
<br>
`.getTimetable()`: <br>
**Asynchronusly** get your current [TimeTable](https://github.com/Tch1b0/dsbmobile.js/wiki/TimeTable), based on your credentials. <br>
<br>
`.getNewsPosts()`: <br>
**Asynchronusly** get a [NewsPostCollection](https://github.com/Tch1b0/dsbmobile.js/wiki/NewsPostCollection), based on your credentials <br>
<br>
`.getDocumentPosts()`: <br>
**Asynchronusly** get a [DocumentPostCollection](https://github.com/Tch1b0/dsbmobile.js/wiki/DocumentPostCollection), based on your credentials <br>
<br>
`.toJSON()`: <br>
Returns the Dsmobile object as a `JSON` object. <br>
<br>
`.fromJSON(data: object)`: <br>
Creates a new `Dsmobile` object from the `JSON` data
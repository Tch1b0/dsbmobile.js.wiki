`WrongCredentials` is thrown if either your token or your username/password is wrong.
<br><br>
`MissingToken` is thrown if you try to fetch a resource when there is no token declared.
<br><br>
`Unknown Subject` is thrown if you try to get the full name of a Subject that isn't registered yet
<br><br>
`ServerError` is thrown if the API responds with a `500` status code
<br><br>
`UnknownFetchError` is thrown if something goes wrong with a request and no status code is sent back

Server API

Local Server을 사용하고, http 를 사용하기때문에

`http://localhost:PORT/~api~` 


## APIs

### users
`GET: /, /refresh` <br>
`POST: /login, /signup`<br>
`PATCH: /uploadProfile`<br>

### articles
`GET: /, /:id`<br>
`POST: /write, /comment` <br>
`PATCH: /like` <br>
`DELETE: /comment/:id`<br>

### regions
`GET: / `<br>

### web3
`POST: /userSend, /mint`
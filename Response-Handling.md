The response returns the Object on the frontend. 

_Success and error together in `then()` method:_
```javascript
Vue.ajax({url: "http://example.com"})
    .then(function(response) {
        console.log(response.data);
    }, function(response) {
        console.log(response);
    })
```

_Success and error together in separate methods:_
```javascript
Vue.ajax({url: "http://example.com"})
    .then(function(response) {
        console.log(response.data);
    })
    .catch(function(response) {
        console.log(response);
    })
```

The object in general is the following structure:

```javascript
Vue.ajax.post("http://example.com", {pageNumber: 5})
    .then(function(response) {
        console.log(response.data);
        console.log(response.status);
    });
```

| Response Property | Type             |
| ----------------- | ---------------- |
| data              | Object Or String |
| status            | String           |
| statusText        | String           |
| headers           | String           |
| config            | Object           |
| xhrStatus         | String           |
| request           | Object           |
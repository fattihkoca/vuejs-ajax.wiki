```javascript
Vue.ajax.get(string url[, object data] [,object configurations])
    .then(function success[, function error])
```

| Property         | Required | Type             | Description                                                   |
| ---------------- | -------- | ---------------- | ------------------------------------------------------------- |
| url              | Yes      | String           | A string containing the URL to which the request is sent.     |
| data             | No       | Object           | A plain object that is sent to the server with the request.   |
| configurations   | No       | Object           | A set of key/value pairs that configure the Vue.ajax request. |

##### All ajax request methods and uses are the same:

* Delete method: `Vue.ajax.delete(...)`
* Get method: `Vue.ajax.get(...)`
* Head method: `Vue.ajax.head(...)`
* Jsonp method: `Vue.ajax.jsonp(...)`
* Patch method: `Vue.ajax.patch(...)`
* Post method: `Vue.ajax.post(...)`
* Put method: `Vue.ajax.put(...)`

All of the above methods are a shorthand method of the `Vue.ajax()`: 

```javascript
Vue.ajax({
    url: "http://example.com",
    method: "get" // post, put, patch, delete, head, jsonp
}).then(function(response) {
    console.log("Success", response.data)
}, function(response) {
    console.log("Error", response.statusText)
})
```

## Configurations

| Configuration                                 | Type             | Default | Available                                  |
| --------------------------------------------- | ---------------- | ------- | ------------------------------------------ |
| [`assets`](https://github.com/fattihkoca/vuejs-ajax/wiki/Assets)                          | String Or Object | -       | -                                          |
| [`async`](https://github.com/fattihkoca/vuejs-ajax/wiki/Asynchronous)                            | Boolean          | true    | true, false                                |
| [`cache`](https://github.com/fattihkoca/vuejs-ajax/wiki/Cache)                            | Boolean          | false   | true, false                                |
| [`complete`](https://github.com/fattihkoca/vuejs-ajax/wiki/Complete)                      | Function         | -       | -                                          |
| [`csrf`](https://github.com/fattihkoca/vuejs-ajax/wiki/CSRF)                              | Boolean          | true    | true, false                                |
| [`data`](https://github.com/fattihkoca/vuejs-ajax/wiki/Sending-With-Data)                              | Object           | -       | -                                          |
| [`fileInputs`](https://github.com/fattihkoca/vuejs-ajax/wiki/File-Uploading)              | Element Object   | -       | Input file upload objects                  |
| [`hardReloadOnError`](https://github.com/fattihkoca/vuejs-ajax/wiki/Hard-Reload) | Boolean          | false   | true, false                                |
| [`history`](https://github.com/fattihkoca/vuejs-ajax/wiki/History)                        | Boolean          | false   | true, false                                |
| [`headers`](https://github.com/fattihkoca/vuejs-ajax/wiki/HTTP-Headers)                        | Object           | -       | -                                          |
| [`method`](https://github.com/fattihkoca/vuejs-ajax/wiki/Methods)                          | String           | get     | delete, get, head, jsonp, patch, post, put |
| [`preventDuplicate`](https://github.com/fattihkoca/vuejs-ajax/wiki/Prevent-Duplicate-Requests)     | Boolean          | true    | true, false                                |
| [`scrollTop`](https://github.com/fattihkoca/vuejs-ajax/wiki/Scroll-Top)                   | Boolean          | false   | true, false                                |
| [`timeout`](https://github.com/fattihkoca/vuejs-ajax/wiki/Timeout)                        | Integer          | 60000   | Time in milliseconds                       |
| [`title`](https://github.com/fattihkoca/vuejs-ajax/wiki/Title)                            | String           | -       | -                                          |
| [`url`](https://github.com/fattihkoca/vuejs-ajax/wiki/Methods)                             | String           | -       | -                                          |
| [`urlData`](https://github.com/fattihkoca/vuejs-ajax/wiki/Query-String)                       | Object           | -       | -                                          |
| [`withCredentials`](https://github.com/fattihkoca/vuejs-ajax/wiki/With-Credentials)       | Boolean          | false   | true, false                                |
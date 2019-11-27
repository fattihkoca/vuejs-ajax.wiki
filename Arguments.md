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
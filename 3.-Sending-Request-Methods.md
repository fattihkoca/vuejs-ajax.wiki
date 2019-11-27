## Examples
```javascript
Vue.ajax.get("http://example.com").then(function(response) {
    console.log("Success", response.data)
}, function(response) {
    console.log("Error", response.statusText)
});
```

If you want to send data to the backend:

```javascript
Vue.ajax.get("http://example.com", {
    param1: "First parameter",
    param2: "Second parameter"
}).then(function(response) {
    console.log("Success", response.data)
}, function(response) {
    console.log("Error", response.statusText)
})
```

Or if you want to make some configurations:

```javascript
Vue.ajax.get("http://example.com", {
    param: "Send parameter"
}, {
    history: true,
    scrollTop: true,
}).then(function(response) {
    console.log("Success", response.data)
}, function(response) {
    console.log("Error", response.statusText)
})
```

#### Get Method
```
Vue.ajax.get(string url[, object data] [,object configurations])
    .then(function success[, function error])
```

#### Post Method
```
Vue.ajax.post(string url[, object data] [,object configurations])
    .then(function success[, function error])
```

## Arguments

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
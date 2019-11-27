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
        console.log(response.data)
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

## <a name="response-format"></a> Response Format

If the content type on the server is "`application/json`", the `response.data` is automatically converted to a `JSON object`. If the content type is anything else, the result is returned as `plain text`.

PHP:
```php
header("Content-type: application/json; charset=utf-8");
echo json_encode($array);
```

PHP (Laravel):
```php
Route::get("http://example.com", function () {
    return json_encode($array);
});
```

Vue.js
```javascript
Vue.ajax.get("http://example.com", {})
    .then(function(response) {
        console.log(response.data)
    });
```

## <a name="error-handling"></a> Error Handling
There are two ways to use:

##### 1 - In `then()` method
```javascript
Vue.ajax.get("http://example.com/not-existing-path", [data])
    .then(function(response) {
        console.log(response.data)
    }, function(response) {
        console.log("Error: ", response.statusText);
    }); // "Error: Not Found"
```

##### 2 - In `catch()` method
```javascript
Vue.ajax.get("http://example.com/not-existing-path", [data])
    .then(function(response) {
        console.log(response.data)
    }).catch(function(response) {
        console.log("Error: ", response.statusText);
    }); // "Error: Not Found"
```
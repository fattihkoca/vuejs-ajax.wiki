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
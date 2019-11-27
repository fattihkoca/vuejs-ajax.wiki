An object of additional header key/value pairs to send along with requests using the XMLHttpRequest transport.

```javascript
Vue.ajax.get("http://example.com", {}, {
    headers: {
        "Content-Type": "application/json",
        "Accept": "application/json, text/plain, */*"
    }
});
```
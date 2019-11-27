A function to be called when the request finishes (`Success` or `error` callbacks are executed). 

```javascript
Vue.ajax.get("http://example.com", {}, {
    complete: function(response) {
        console.log(response.status)
    }
});
```

```javascript
// ES6
Vue.ajax.get("http://example.com", {}, {
    complete: response => {
        console.log(response.status)
    }
});
```
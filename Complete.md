A function to be called when the request finishes (`Success` or `error` callbacks are executed). 

```javascript
// ES5
Vue.ajax.get("http://example.com", {}, {
    complete: function(response) {
        console.log(response.status)
    }
});

// ES6
Vue.ajax.get("http://example.com", {}, {
    complete: response => {
        console.log(response.status)
    }
});
```
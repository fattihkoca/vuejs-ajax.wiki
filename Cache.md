If set to false, it will force requested pages not to be cached by the browser. 

Default value is `false`.

```javascript
Vue.ajax.get("http://example.com", {}, {
    cache: false
});
```
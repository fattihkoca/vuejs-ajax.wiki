Assets setting is used to push new asset files (CSS or JS) in the document.

### Pushing single asset file
```javascript
Vue.ajax.get([url], [data], {
    assets: "path/css/style.css"
});
```

### Pushing multiple asset files
```javascript
Vue.ajax.get("http://example.com", {}, {
    assets: ["assets/css/style.css", "assets/js/script.js"]
});
```
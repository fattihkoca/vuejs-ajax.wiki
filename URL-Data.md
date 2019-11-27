With this setting, you can add serialized query string to the URL you are sending.

```javascript
Vue.ajax.get("http://example.com", {}, {
    urlData: [
        {category: "Accessories"},
        {page: 15}
    ]
});
```

The URL will be like this when sending the request:  
```http request
http://example.com?category=Accessories&page=15
```
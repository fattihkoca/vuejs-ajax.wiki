With Credentials property is a Boolean that indicates whether or not cross-site Access-Control requests should be made using credentials such as cookies, authorization headers or TLS client certificates. Setting withCredentials has no effect on same-site requests. There is a detailed explanation 
[here](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/withCredentials). 

Default value is `false`.
```javascript
Vue.ajax.get("http://example.com", data, {
    withCredentials: false
});
```
The HTTP method to use for the request (e.g. "get", "post", "put"). 

Default value is `get`.

Available methods: [`get`](#get), [`post`](#post), [`put`](#put), [`delete`](#delete), [`patch`](#patch), [`head`](#head), [`jsonp`](#jsonp). 

#### Get
```javascript
Vue.ajax({
    url: "http://example.com",
    method: "get"
});

// The shorthand method:
Vue.ajax.get("http://example.com", {});
```

#### Post
```javascript
Vue.ajax({
    url: "http://example.com",
    method: "post"
});

// The shorthand method:
Vue.ajax.post("http://example.com", {});
```

#### Put
```javascript
Vue.ajax({
    url: "http://example.com",
    method: "put"
});

// The shorthand method:
Vue.ajax.put("http://example.com", {});
```

#### Delete
```javascript
Vue.ajax({
    url: "http://example.com",
    method: "delete"
});

// The shorthand method:
Vue.ajax.delete("http://example.com", {});
```

#### Patch
```javascript
Vue.ajax({
    url: "http://example.com",
    method: "patch"
});

// The shorthand method:
Vue.ajax.patch("http://example.com", {});
```

#### Head
```javascript
Vue.ajax({
    url: "http://example.com",
    method: "head"
});

// The shorthand method:
Vue.ajax.head("http://example.com", {});
```
#### Jsonp
```javascript
Vue.ajax({
    url: "http://example.com",
    method: "jsonp"
});

// The shorthand method:
Vue.ajax. jsonp("http://example.com", {});
```

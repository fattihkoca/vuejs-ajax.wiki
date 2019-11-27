History setting is usage of PushState (HTML history API). Received datas after requests to this property are stored in the history with the history.pushState browser property.

PushState (changing the URL of the page without refreshing the page) to create a faster browsing experience.  This means less elements to load and therefore faster browsing. There is a detailed explanation to [here](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState).

Default value is `false`.

```javascript
Vue.ajax.get("http://example.com", {}, {
    history: true
});
```

#### Adding version for history with HTML
Layouts can be forced to do a hard reload when assets or html changes. First set the initial layout version in your header with a custom `meta` tag.

HTML:
```
<meta http-equiv="x-history-version" content="ABCDEFGH">
```
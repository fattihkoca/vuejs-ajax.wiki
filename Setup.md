`npm install vuejs-ajax --save`  

You have two ways to setup vuejs-ajax:  

#### CommonJS (Webpack/Browserify)
1. ES6
```javascript
import ajax from 'vuejs-ajax'
Vue.use(ajax)
```

2. ES5
```javascript
var ajax = require('vuejs-ajax')
Vue.use(ajax)
```
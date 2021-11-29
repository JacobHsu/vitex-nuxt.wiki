nuxt.config.js

```js
  plugins: [
    '@/plugins/element-ui',
    '@/plugins/utils'
  ],
```

plugins\utils.js

```js
import Vue from "vue";

export default () => {
  Vue.filter("formatTradeSymbol", function(val) {
    if (!val) { return val; }
    let arr = val.split("_");
    arr = arr.map(item => item.split("-")[0]);
    return arr.join("/");
  });
};
```
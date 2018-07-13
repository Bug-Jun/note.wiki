### IE浏览器中"URLSearchParams"未定义:
`npm install url-search-params-polyfill --save`  
App.vue文件添加：  
`import 'url-search-params-polyfill';`

### IE报错：vuex requires a Promise polyfill in this browser
`npm install --save babel-polyfill`  
修改webpack.config.js（webpack.base.conf.js）文件:
```
module.exports = {
    entry: {
        app: ["babel-polyfill", "./src/main.js"]
    }
};
```

### 用localStorage将Vuex状态持久化
`npm install vuex-persistedstate --save-dev`
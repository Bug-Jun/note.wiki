### 创建新项目
执行命令：
```
vue init webpack <项目名>
```

### IE浏览器中"URLSearchParams"未定义:
安装url-search-params-polyfill：
```
npm install url-search-params-polyfill --save
```  

App.vue文件添加：  
```
import 'url-search-params-polyfill';
```

### IE报错：vuex requires a Promise polyfill in this browser
安装babel-polyfill：
```
npm install --save babel-polyfill
```  

修改webpack.config.js（webpack.base.conf.js）文件:
```
module.exports = {
    entry: {
        app: ["babel-polyfill", "./src/main.js"]
    }
};
```

### 用localStorage将Vuex状态持久化
安装vuex-persistedstate：
```
npm install vuex-persistedstate --save-dev
```  

在vuex引入vuex-persistedstate：
```
import createPersistedState from 'vuex-persistedstate'

export default new Vuex.Store({
    ...
    ...
    plugins: [createPersistedState({
        //指定键名-默认vuex
        key: xxx,
        //保存指定内容
        paths: ["path1","path2"]
    })]
})
```
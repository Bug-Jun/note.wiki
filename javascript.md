### 阻止事件冒泡 

```
function(event){
    var e = event || window.event
    e.stopPropagation()
}
```

### 取消事件的默认动作
```
function(event){
    var e = event || window.event
    e.preventDefault()
}
```

### 取消事件的默认动作
```
function(event){
    var e = event || window.event
    e.preventDefault()
}
```

### 更改this指向
```
function.apply(obj,args);
function：执行的函数；
obj：设置this指向的元素；
args：传递的参数，多个参数以数组形式传递
```

### 合并数组
```
function extend() {
    var obj,copy,destination,source
    for(var i = arguments.length - 1;i>0;i--) {
        destination = arguments[i - 1]
        source = arguments[i]
        if(dataType(source,"Object") || dataType(source,"Array")) {
            for(var property in source) {
                obj = source[property]
                if( dataType(obj,"Object") || dataType(obj,"Array") ) {
                    copy = dataType(obj,"Object") ? {} : []
                    var extended = extend(copy,obj)
                    destination[property] = extended
                }else {
                    destination[property] = source[property]
                }
            }
        } else {
            destination = source
        }
    }
    return destination
}

//判断数据类型
function dataType (data,type){
    return Object.prototype.toString.call(data)=='[object '+type+']';
}
```

### 格式化日期
```
function (date,fmt) {
    var o = {
        "M+": date.getMonth() + 1, //月份
        "d+": date.getDate(), //日
        "h+": date.getHours(), //小时
        "m+": date.getMinutes(), //分
        "s+": date.getSeconds(), //秒
        "q+": Math.floor((date.getMonth() + 3) / 3), //季度
        "S": date.getMilliseconds() //毫秒
    };
    if (/(y+)/.test(fmt)) fmt = fmt.replace(RegExp.$1, (date.getFullYear() + "").substr(4 - RegExp.$1.length));
    for (var k in o)
    if (new RegExp("(" + k + ")").test(fmt)) fmt = fmt.replace(RegExp.$1, (RegExp.$1.length == 1) ? (o[k]) : (("00" + o[k]).substr(("" + o[k]).length)));
    return fmt;
}
```
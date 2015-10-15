## Class: Nex.Ajax 
>- module: Nex/Ajax
- extends: Nex.AbstractComponent
- xtype: ajax
- 依赖: Nex/util/SubmitForm

创建方法
```javascript
//new方式
new Nex.Ajax(opts);
//api
Nex.Ajax.create(opts);
//xtype方式 建议
Nex.Create('ajax')
```

## configs 参数
>**注：Nex.Ajax主要是对$.ajax进行封装 所以参数基本和$.ajax一样 这里只对特殊或新增参数说明**

### url
> string|function 默认值: ''

如果是function时:
```javascript
//全局方式
var ajax = Nex.Create('ajax', {
	url : function(data, success, error, opts){
		setTimeout(function(){
			success('加载完成');// or error()
		},1000)
	},
	onSuccess : function(str){
		console.log(str);//print 加载完成
	}
});
```

### dataFilter 
> function 默认值: null

对返回数据进行数据过滤并返回，注意此出的data是经过$.ajax的dataFilter过滤了一次，但是这样会导致$.ajax的dataFilter无法设置,如果确定要绑定jquery的dataFilter可以绑定onAjaxReady或者通过jquery的全局设置来设置。

examples:
```javascript
//AMD方式加载
require(['Nex/ajax'], function(ajax){
	ajax.create({
		onAjaxReady : function(opts){
			opts.dataFilter = function(s){ return s+'0'; }
		},
		dataFilter : function(s){//此处的s是  s+'0'
			return s+'0'; //这里返回的s+'0'+'0'
		}
	})
});
```

### sendType
> string 默认值: ajax 可选值: ajax,form,file

- ajax：
	使用$.ajax提交数据
- form：
	使用表单+iframe方式提交数据
- file：
	使用表单+iframe方式提交数据用于文件上传
  
### responseXML
> boolean 默认值: false

只有当sendType=form或file才有效
因为form和file都是使用form+iframe方式提交。如果为true 则服务端返回的数据格式必须为xml格式eg:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<root><![CDATA[返回内容]]></root>
```
examples:
```javascript
/**
xml.php返回数据:
<?xml version="1.0" encoding="UTF-8"?>
<root><![CDATA[Hello Nex!]]></root>
*/
var ajax = Nex.Create('ajax', {
	url : 'xml.php',
	sendType : 'form',
	responseXML : true,
	onSuccess : function(str){
		console.log(str); // print Hello Nex!
	}
})
```
### docRoot
> string 默认值: 'body' 可选值: 任意的html标签

sendType=form|file才有效
根据返回的内容来选使用标签，如果只是返回的文本数据用body就行了，如果返回的是html格式 如果没经过转义 可以使用textarea

```javascript
/**
res.php返回数据:
<textarea>Hello Nex!</textarea>
*/
var ajax = Nex.Create('ajax', {
	url : 'res.php',
	sendType : 'form',
	responseXML : true,
	docRoot : 'textarea',
	onSuccess : function(str){
		console.log(str); // print Hello Nex!
	}
});
```

### injectFields
> jqSelector 默认值: ''

sendType=form|file才有效
注入一个表单字段，提交时会随表单一起提交到服务器


### fileFields
> fileFields 默认值: ''

sendType=form|file才有效
注入一个表单字段type=file，提交时会随表单一起提交到服务器
作用同injectFields

```javascript
/**
upload.php返回数据:
*/
var ajax = Nex.Create('ajax', {
	url : 'res.php',
	sendType : 'file',
	fileFields : $('#myform input[type=file]'),
	onSuccess : function(str){
		console.log(str); 
	}
});
```


| Name  | Type  | Default  |  Description |
| :------------ | :------------ | :------------ | :------------ |
|  url | string,function  |   |  请求地址,可以是一个function(data, success, error, opts){}的自定义请求 |
|  dataFilter | function  | null  |  对返回数据进行数据过滤并返回，注意此出的data是经过$.ajax的dataFilter过滤了一次，但是这样会导致$.ajax的dataFilter无法设置,如果确定要绑定jquery的dataFilter可以绑定onAjaxReady来设置 eg:`on('onAjaxReady', function(opts){opts.dataFilter=func})` |
| sendType  |  string | ajax  | 可选值:ajax,form,file。分别表示使用ajax方式提交,表单提交,表单文件上传  |
|  responseXML |  boolean |  false |  只有当sendType=form或file才有效,因为form和file都是使用form+iframe方式提交。如果为true 则服务端返回的数据格式必须为xml格式eg:`<?xml version="1.0" encoding="UTF-8"?><root><![CDATA[返回内容]]></root>`|
| docRoot  | string  | body  | 只有当sendType=form,file且responseXML=false才有效 eg:docRoot=textarea时`<textarea>返回内容</textarea>`  |
|  injectFields | jqSelector  |   | 在提交表单把injectFields的元素移到表单内一起提交到服务器  |
|  fileFields | jqSelector  |   |  在提交表单把fileFields的元素移到表单内一起提交到服务器 |

### Events 事件
| Name  | Argument  | Description  |
| :------------ | :------------ | :------------ |
|  onAjaxReady |  opts | 在参数准备好时触发,在这里我们可以做些参数修改动作  |
| onBeforeSend  | opts  |  在发送请求前触发 返回false可阻止事件并终止发送，在这里我们可以做些是否需要发送当前请求判断 |
| onAjaxStart  |  opts |  请求开始发送之前触发，在这里我们可以显示一些loading或其他操作 |
|  onAjaxStop | opts  |  请求结束后完成后触发, 比onComplete触发早 |
| onSuccessHook  | data, statusText  |  请求成功后触发，此事件和onSuccess的区别在于如果返回false会阻止onSuccess触发。这里的data只经过$.ajax的dataFilter处理 |
| onSuccess  |  data, statusText | 参考onSuccessHook，data是经过参数dataFilter处理  |
|  onError | xhr, statusText, throw  |  请求失败后触发 |
|  onComplete |  xhr, textStatus |  请求完成后触发 |
| onAbort  | xhr, textStatus  |  主动取消请求 |

### Methods API
| Name  | Argument  | Description  |
| :------------ | :------------ | :------------ |
|static get| url, [data, func, dataType] | **用法**类似$.get |
|static post| url, [data, func, dataType] | **用法**类似$.post |
|static when| deferred, ... | **用法**类似$.when eg：`Nex.when(Nex.Ajax.create(),Nex.Ajax.create()).done(func)` |
| getDeferred |  | 获取deferred对象 |
| abort | func1, func2,... | 如果不带参数则取消当前请求,否则绑定onAbort |
| success |func1, func2,... | 绑定onSuccess |
| error | 同上| onError |
| complete |  同上| onComplete |
| done |  同上| onSuccess |
| fail |  同上| onError |
| always |  同上| onComplete |

### examples 实例：
```javascript
require('Nex/Ajax', function(ajax){
	ajax.create({
		url : 'demo',
		type : 'post',
		dataType : 'json',
		onAjaxStart : function(){  },
		onSuccess : function(data){}
	});
});
```
xtype方式：
```javascript
Nex.Create('ajax', {});
```

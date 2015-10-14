### Class: Nex.Ajax 
- module: Nex/Ajax
- extends: Nex.AbstractComponent
- xtype: ajax
- 依赖: Nex/util/SubmitForm
### configs 参数
**注：Nex.Ajax主要是对$.ajax进行封装 所以参数基本和$.ajax一样 这里只对特殊或新增参数说明**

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
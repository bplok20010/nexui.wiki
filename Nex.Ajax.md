# Class: Nex.Ajax 
###### module:Nex/Ajax
###### extends: Nex.AbstractComponent
###### xtype: ajax
###### 依赖:Nex/util/SubmitForm
### configs 参数
**注：Nex.Ajax主要是对$.ajax进行封装 所以参数基本和$.ajax一样 这里只对特殊或新增参数说明**

| Name  | Type  | Default  |  Description |
| :------------ | :------------ | :------------ | :------------ |
|  url | string,function(data, success, error, opts)  |   |  请求地址,可以是一个func自定义请求 |
| sendType  |  string | ajax  | 可选值:ajax,form,file。分别表示使用ajax方式提交,表单提交,表单文件上传  |
|  responseXML |  boolean |  false |  只有当sendType=form或file才有效,因为form和file都是使用form+iframe方式提交。如果为true 则服务端返回的数据格式必须为xml格式eg:`<?xml version="1.0" encoding="UTF-8"?><root><![CDATA[返回内容]]></root>`|
## 反馈提交模块

> 请求路径：http://opensource.desu.pub/openswu/reportIssue

### 0. 提交反馈：
请求格式：

	{
    "swuID":"xxxxxxxxxxxxx",
	"issue":"xxxxxxxxxxxxx",
    "contact":"xxxxxxxxxxx"
	}

|参数|说明|
|---|---|
|swuID|（可选）学号，目前仅支持本科生。|
|issue|提交的bug和反馈|
|contact|（可选）提交者的联系方式|

> 除可选参数外各参数均为必要参数

响应格式：

    谢谢反馈。

当issue为空时，返回参数错误:

    参数错误，issue不能为空。

当发生未知错误时，返回未知错误:

    发生了未知错误。

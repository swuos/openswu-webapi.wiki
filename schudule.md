## 课表查询模块

> 请求路径：http://opensource.desu.pub/openswu/schedule

### 0. 查询：
请求格式：

	{
    "swuID":"xxxxxxxxxxxxx",
	"password":"xxxxxxxxxx",
    "xn":"xxxxxxx",
    "xq":"xxxxxxx"
	}

|参数|说明|
|---|---|
|swuID|学号，目前仅支持本科生|
|password|密码，校园网账户密码|
|xn|学年，要查询的学年数，例：当xn==2014，查询2014-2015学年|
|xq|学期，要查询的学期数|

响应格式：

    {
    "kbList": [
    {
      "cdmc": "25-0704",
      "jcs": "1-3",
      "kcmc": "数据结构",
      "xm": "XX",
      "xqj": "1",
      "xqmc": "北区",
      "zcd": "7-15周"
    },
    ………(省略数组项)
    {
      "cdmc": "25-0704",
      "jcs": "8-10",
      "kcmc": "JAVA程序设计",
      "xm": "XX",
      "xqj": "7",
      "xqmc": "北区",
      "zcd": "3-11周"
    }
    ]
    }

|参数|说明|
|---|---|
|kbList|课程信息封装在名称为kbList的json数组中|
|cdmc|场地名称（教室位置），需注意体育课的场地会是第一运动场等等|
|jcs|节次数|
|kcmc|课程名称|
|xm|教师姓名|
|xqj|星期几|
|xqmc|南区（或北区）|
|zcd|周次|

> 参数格式同实例响应格式完全相同，无须过多解释。

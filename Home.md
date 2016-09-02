## API 文档

我们有很多独立的功能模块：

- [成绩查询模块](https://github.com/swuos/openswu-webapi/wiki/grade)
- [课表查询模块](https://github.com/swuos/openswu-webapi/wiki/schudule)
- [反馈提交模块](https://github.com/swuos/openswu-webapi/wiki/reportIssue)
- [定时退网模块](https://github.com/swuos/openswu-webapi/wiki/quitnet)
- [失物招领模块](https://github.com/swuos/openswu-webapi/wiki/lostfound)
- [个人信息查询模块](https://github.com/swuos/openswu-webapi/wiki/info)
- [校园卡功能模块](https://github.com/swuos/openswu-webapi/wiki/ecard)
- [图书馆信息查询模块](https://github.com/swuos/openswu-webapi/wiki/library)

### 关于认证

无论是部署本项目为他人提供服务,还是调用它,也许都应该完成最起码的认证.因此我们实现了一个满足Basic方式的认证,调用的方式非常简单：

    @path("/myresource")
    public class MyResource(){
        private SecurityFilter filter;

        @context
        ContainerRequest cr;

        @GET
        public String getIt(){
            filter.filter(cr);
            return "got it";
        }

    }

如上所示，使用者可以调用`SecurityFilter`的对象的`filter()`方法来实现一个Basic方式的认证。该方法需要传入一个`ContainerRequest`的对象，我们可以通过`@context`注解来注入，如上代码所示。

认证的用户名和密码在`SecurityFilter`类中很显眼的位置设置，使用者可以随意修改。非常显然，如果服务器设置了认证，想要调用以上功能模块的API，Basic认证在每一次请求中都是必不可少的。

本系统初始的认证方式中，username为opensource，password为freedom。

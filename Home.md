`think-api` 是一个`thinkphp`开发使用的接口相关扩展包

1. [安装](Installation)
2. [配置](Configuration)
3. [路由](Route)
4. [响应](Response)
5. [JWT](JWT)





`thinp-api` 是给开发者提供的一套API工具，帮助你方便快捷的建造你自己的API，有什么使用问题和反馈建议请在[issue](https://github.com/czewail/thinp-api/issues)中提出



另外，欢迎Star和Fork该项目😄😄😄😄😄


## CHANGELOG
#### 1.1.0-beta1
- 修复 php7 以下环境调用`response::array`报错的问题
- 添加全新状态码别名方法调用
- 移除动词方法别名调用生成Http异常（现在统一使用状态码别名）
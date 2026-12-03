# 旺康堂药店小程序 · WangKangTang

旺康堂药店微信小程序的前端源码。项目使用原生小程序框架和 TypeScript，当前仓库包含小程序首页、公告详情，以及接口和状态管理模块。

相关项目：[旺康堂后台管理端源码](https://github.com/HuaHua-Technophile/WangKangTangAdmin)。

## 本地查看

1. 通过仓库根目录的项目配置，在微信开发者工具中导入本项目。使用你有权限的测试小程序配置。
2. 如需恢复或更新第三方依赖，在 `miniprogram` 目录运行 `npm ci`，随后在开发者工具中重新构建 npm。
3. 在开发者工具中编译项目。访问业务接口时使用有权访问的测试后端和测试账号。

## 源码导航

| 路径 | 内容 |
| --- | --- |
| [`miniprogram/pages`](miniprogram/pages/) | 首页和公告详情 |
| [`miniprogram/api`](miniprogram/api/) | 接口调用 |
| [`miniprogram/stores`](miniprogram/stores/) | 状态管理 |
| [`miniprogram/app.json`](miniprogram/app.json) | 页面注册与小程序配置 |

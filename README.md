# 旺康堂药店小程序 · WangKangTang

![生成插图：柜台上的空白公告折页与琥珀色玻璃瓶](docs/showcase/banner.jpg)

*封面为生成插图。*

这是旺康堂药店微信小程序的前端。首页把轮播、公告和热销商品卡片放在一起。进入公告详情后，可以看到标题、时间、配图和正文。仓库里注册了这两个页面。

[看项目介绍](https://huahua-technophile.github.io/WangKangTang/) · [查看管理端源码](https://github.com/HuaHua-Technophile/WangKangTangAdmin)

## 从首页点开一条公告

首页请求公告列表后，把结果放进共享状态。点击一条公告会把 ID 传给详情页。详情页从当前列表找到对应条目，用 `mp-html` 显示正文，并在有配图时显示图片。公告没有封面图时，首页直接显示标题。

首页也有搜索框和商品卡片上的加号。这两个入口在当前源码中没有接上对应操作。

## 在本机调试

1. 克隆仓库后，在[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)中导入仓库根目录，使用自己的测试 AppID。项目配置会在 `miniprogram/` 下编译 TypeScript 和 Sass。
2. 预览前，在 [`miniprogram/api/request.ts`](miniprogram/api/request.ts) 中把 `BASE_URL` 改成你有权访问的测试接口地址。使用测试数据，并按微信小程序的要求配置请求域名。
3. 仓库已经带有构建过的 npm 组件。需要重新生成时，在 `miniprogram/` 下运行 `npm ci`，然后在开发者工具中[构建 npm](https://developers.weixin.qq.com/miniprogram/dev/devtools/npm.html)。
4. 在开发者工具中编译项目，先从首页加载测试公告，再点一条进入详情，核对图片和正文显示。

后端接口服务需单独准备，[管理端仓库](https://github.com/HuaHua-Technophile/WangKangTangAdmin)保存的是管理界面源码。

## 源码从哪里读

| 路径 | 对应内容 |
| --- | --- |
| [`miniprogram/pages/index/`](miniprogram/pages/index/) | 首页和公告入口 |
| [`miniprogram/pages/bulletinDetail/`](miniprogram/pages/bulletinDetail/) | 公告时间、图片及正文 |
| [`miniprogram/stores/bulletinStore.ts`](miniprogram/stores/bulletinStore.ts) | 首页和详情共用的公告列表 |
| [`miniprogram/app.json`](miniprogram/app.json) | 页面注册与小程序配置 |

# 旺康堂药店小程序 · WangKangTang

![生成插图：柜台上的空白公告折页与琥珀色玻璃瓶](docs/showcase/banner.jpg)

*封面为生成插图。*

这是旺康堂药店微信小程序的前端。首页把轮播、公告和热销商品卡片放在一起。进入公告详情后，可以看到标题、时间、配图和正文。仓库里注册了这两个页面。

[📢 走一遍公告](#用一条公告验收首页与详情) · [🧭 跟读源码](#源码从哪里读)

[项目网站](https://huahua-technophile.github.io/WangKangTang/) · [🧰 本机调试](#在本机调试) · [管理端](https://github.com/HuaHua-Technophile/WangKangTangAdmin)

给测试接口准备两条公告，一条带图、一条只写标题和正文。先看首页分别怎么显示，再点进去核对详情。这个小例子也能帮你定位「直接打开详情时为什么为空」。

## 从首页点开一条公告

首页请求公告列表后，把结果放进共享状态。点击一条公告会把 ID 传给详情页。详情页从当前列表找到对应条目，用 `mp-html` 显示正文，并在有配图时显示图片。公告没有封面图时，首页直接显示标题。

详情页显示的是创建与更新时间中较晚的一项（两个时间都有效时）。直接进入详情路由时，如果当前还没有加载公告列表，就需要先返回首页。

首页也有搜索框和商品卡片上的加号。这两个入口在当前源码中没有接上对应操作。

## 在本机调试

1. 克隆仓库。在打开开发者工具前，先到 [`miniprogram/api/request.ts`](miniprogram/api/request.ts) 把预置的 `BASE_URL` 换成你有权访问的测试接口。首页一加载就会请求轮播、公告和热销商品，测试数据中的配图与富文本图片也应指向测试资源。
2. 在[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)中导入仓库根目录，选择自己的测试 AppID，并为它配置测试请求域名。项目配置会在 `miniprogram/` 下编译 TypeScript 和 Sass。
3. 仓库已经带有构建过的 npm 组件。需要重新生成时，在 `miniprogram/` 下运行 `npm ci`，然后在开发者工具中[构建 npm](https://developers.weixin.qq.com/miniprogram/dev/devtools/npm.html)。
4. 在开发者工具中编译项目，先从首页加载测试公告，再点一条进入详情，核对图片和正文显示。

后端接口服务需单独准备，[管理端仓库](https://github.com/HuaHua-Technophile/WangKangTangAdmin)保存的是管理界面源码。

### 公告没显示，先查哪里

- **首页显示「暂无公告」。** 在开发者工具的网络面板核对请求实际发到了哪个域名，再检查测试接口是否返回公告列表。
- **详情页空白。** 回到首页，等公告卡片出现后再点进去。详情页按传入 ID 查找当前内存中的列表，不会单独请求一条公告。

## 用一条公告验收首页与详情

[![旺康堂公告流程图，首页加载列表并保存共享状态，点击公告传入 ID，详情读取同一条公告](docs/showcase/announcement-flow.jpg)](docs/showcase/announcement-flow.jpg)

准备一条只有标题和正文的测试公告，再准备一条带配图的。首页卡片和详情页表现不同，分别打开两条就能看出来。

| 在哪里 | 应看到什么 |
| --- | --- |
| 首页公告栏 | 有配图时显示配图，没有时显示标题。点击其中一条进入详情。 |
| 公告详情 | 通过公告 ID，从首页已取得的列表里找到同一条记录，再显示标题、时间、配图和富文本正文。 |
| 直接打开详情或首页加载失败时 | 内存里可能没有对应的公告。先回到首页确认列表请求成功，再实际点击那张卡片。 |

核对测试公告时使用自己的配图和示例文字。首页轮播和显示热销商品都从测试接口拿数据，源码里的搜索框和商品加号暂时没有完整后续流程。

## 源码从哪里读

| 路径 | 对应内容 |
| --- | --- |
| [`miniprogram/pages/index/`](miniprogram/pages/index/) | 首页和公告入口 |
| [`miniprogram/pages/bulletinDetail/`](miniprogram/pages/bulletinDetail/) | 公告时间、图片及正文 |
| [`miniprogram/stores/bulletinStore.ts`](miniprogram/stores/bulletinStore.ts) | 首页和详情共用的公告列表 |
| [`miniprogram/app.json`](miniprogram/app.json) | 页面注册与小程序配置 |

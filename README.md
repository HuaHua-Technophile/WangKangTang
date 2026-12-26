<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTang@main/docs/showcase/banner.jpg" width="960" alt="旺康堂药店小程序封面，柜台上的公告折页和琥珀色玻璃瓶">
</p>

<h1 align="center"><a name="旺康堂药店小程序--wangkangtang"></a><a name="-旺康堂药店小程序--wangkangtang"></a><a name="-旺康堂小程序"></a>🏪 旺康堂小程序</h1>

<div align="center">
  <a href="#guide-3"><img alt="微信小程序" src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F-6252ac?style=flat-square"></a>
  <a href="#guide-1"><img alt="公告详情" src="https://img.shields.io/badge/%E5%85%AC%E5%91%8A%E8%AF%A6%E6%83%85-087c90?style=flat-square"></a>
  <a href="#guide-2"><img alt="测试用例" src="https://img.shields.io/badge/%E6%B5%8B%E8%AF%95%E7%94%A8%E4%BE%8B-7250bd?style=flat-square"></a>
</div>

<div align="center">

**点开一条公告，看清它如何从首页进入详情。** 旺康堂的微信小程序前端包含首页与公告详情。首页还有轮播和热销商品卡片，详情会显示标题、时间、配图和正文。

</div>

<div align="center">

[📢 公告样例](#从首页点开一条公告) · [🧪 测试详情](#用一条公告验收首页与详情)<br>[项目页](https://huahua-technophile.github.io/WangKangTang/) · [🧰 调试](#在本机调试) · [管理端](https://github.com/HuaHua-Technophile/WangKangTangAdmin)

</div>

<div align="center">

*封面为生成插图。*

</div>

<a name="从首页点开一条公告"></a>
<a name="-从首页点开一条公告"></a>

<a name="guide-1"></a>

## 📢 从首页打开公告

<div align="center">

[![两条虚构公告的首页显示示意。无封面时显示公告标题，有封面时显示公告配图。](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTang@main/docs/showcase/bulletin-cards.png)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTang@main/docs/showcase/bulletin-cards.png)

</div>

<div align="center">

*上图使用虚构公告演示首页的两种显示方式。*

</div>

首页请求公告列表后，把结果放进共享状态。点击一条公告会把 ID 传给详情页。详情页从当前列表找到对应条目，用 `mp-html` 显示正文，并在有配图时显示图片。公告没有封面图时，首页直接显示标题。

详情页显示的是创建与更新时间中较晚的一项（两个时间都有效时）。直接进入详情路由时，如果当前还没有加载公告列表，就需要先返回首页。

首页也有搜索框和商品卡片上的加号。这两个入口在当前源码中没有接上对应操作。

<a name="用一条公告验收首页与详情"></a>

<a name="guide-2"></a>

## 🧪 用一条公告验收首页与详情

<div align="center">

[![旺康堂公告流程图，首页加载列表并保存共享状态，点击公告传入 ID，详情读取同一条公告](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTang@main/docs/showcase/announcement-flow.jpg)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/WangKangTang@main/docs/showcase/announcement-flow.jpg)

</div>

准备一条只有标题和正文的测试公告，再准备一条带配图的。首页卡片和详情页表现不同，分别打开两条就能看出来。

| 在哪里 | 应看到什么 |
| --- | --- |
| 首页公告栏 | 有配图时显示配图，没有时显示标题。点击其中一条进入详情。 |
| 公告详情 | 通过公告 ID，从首页已取得的列表里找到同一条记录，再显示标题、时间、配图和富文本正文。 |
| 直接打开详情或首页加载失败时 | 内存里可能没有对应的公告。先回到首页确认列表请求成功，再实际点击那张卡片。 |

核对测试公告时使用自己的配图和示例文字。首页轮播和显示热销商品都从测试接口拿数据，源码里的搜索框和商品加号暂时没有完整后续流程。

<a name="在本机调试"></a>

<a name="guide-3"></a>

## 🧰 在本机调试

1. 克隆仓库。在打开开发者工具前，先到 [`miniprogram/api/request.ts`](miniprogram/api/request.ts) 把预置的 `BASE_URL` 换成你有权访问的测试接口。首页一加载就会请求轮播、公告和热销商品，测试数据中的配图与富文本图片也应指向测试资源。
2. 在[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)中导入仓库根目录，选择自己的测试 AppID，并为它配置测试请求域名。项目配置会在 `miniprogram/` 下编译 TypeScript 和 Sass。
3. 仓库已经带有构建过的 npm 组件。需要重新生成时，在 `miniprogram/` 下运行 `npm ci`，然后在开发者工具中[构建 npm](https://developers.weixin.qq.com/miniprogram/dev/devtools/npm.html)。
4. 在开发者工具中编译项目，先从首页加载测试公告，再点一条进入详情，核对图片和正文显示。

后端接口服务需单独准备，[管理端仓库](https://github.com/HuaHua-Technophile/WangKangTangAdmin)保存的是管理界面源码。

### 公告没显示，先查哪里

- **首页显示「暂无公告」。** 在开发者工具的网络面板核对请求实际发到了哪个域名，再检查测试接口是否返回公告列表。
- **详情页空白。** 回到首页，等公告卡片出现后再点进去。详情页按传入 ID 查找当前内存中的列表，不会单独请求一条公告。

<a name="源码从哪里读"></a>

## 🗂️ 源码从哪里读

| 路径 | 对应内容 |
| --- | --- |
| [`miniprogram/pages/index/`](miniprogram/pages/index/) | 首页和公告入口 |
| [`miniprogram/pages/bulletinDetail/`](miniprogram/pages/bulletinDetail/) | 公告时间、图片及正文 |
| [`miniprogram/stores/bulletinStore.ts`](miniprogram/stores/bulletinStore.ts) | 首页和详情共用的公告列表 |
| [`miniprogram/app.json`](miniprogram/app.json) | 页面注册与小程序配置 |

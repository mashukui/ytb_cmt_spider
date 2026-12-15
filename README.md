<div align="center">

# YouTube评论采集软件 · YouTube Comment Scraper

[![Release](https://img.shields.io/github/v/release/mashukui/youtube_one_spider?style=flat)](https://github.com/mashukui/youtube_one_spider/releases/) [![最近更新](https://img.shields.io/github/release-date/mashukui/youtube_one_spider?style=flat)](https://github.com/mashukui/youtube_one_spider/releases/) ![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20macOS-blue?style=flat)

</div>

> ⚠️ **本软件已下架，功能已整合进 [YouTube 聚合采集软件 youtube_one_spider](https://github.com/mashukui/youtube_one_spider)，功能更全面、维护更及时，推荐使用聚合版**。

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README.en.md">English</a>
</p>

> 🔥 YouTube评论采集工具 / YouTube comment crawler GUI，支持批量视频的评论采集、Excel/JSON导出。
>
> 💡 支持 Windows / MacOS，无需配置python环境；本仓库仅保留旧版说明，新版请使用 [YouTube 聚合采集软件](https://github.com/mashukui/youtube_one_spider)。
>
> [⬇️下载聚合版](https://github.com/mashukui/youtube_one_spider/releases/) | [🎬聚合版演示](https://www.bilibili.com/video/BV1oUC1zEEsu/) | [🏠聚合版主页](https://mashukui.github.io/youtube_one_spider/) | [💳开通聚合版](https://mgnb.pro/product/youtube)

## 👋 软件简介

`ytb_cmt_spider` 是一款面向YouTube评论数据采集场景的桌面GUI工具，支持批量输入视频链接，自动采集视频评论、评论作者、评论时间、点赞数、语言识别结果等数据，并导出为 CSV/JSON 文件。用户无需配置Python环境，下载客户端后登录即可使用。

它适合以下场景：

| 场景 | 说明 |
| --- | --- |
| ✅ 跨境运营 | 采集YouTube视频评论，了解海外用户反馈、内容偏好和产品评价 |
| ✅ 舆情分析 | 跟踪品牌、事件或话题相关视频评论，观察讨论趋势和用户态度 |
| ✅ 内容创作 | 分析热门视频评论区高频问题、观众兴趣和互动反馈 |
| ✅ 数据研究 | 导出评论文本、作者信息和语言信息，用于后续数据清洗与分析 |

## ⚙️ 功能概览

| 功能 | 说明 | 输出 |
| --- | --- | --- |
| ✅ 批量视频评论采集 | 支持输入多个YouTube视频链接，批量采集评论数据 | CSV、JSON |
| ✅ 评论分页采集 | 自动翻页采集评论列表，减少手动复制和重复操作 | CSV、JSON |
| ✅ 评论语言识别 | 自动识别评论语言，便于筛选不同语种评论 | CSV、JSON |
| ✅ 评论互动数据 | 采集评论时间、点赞数等互动字段 | CSV、JSON |
| ✅ 自动保存 | 采集过程中持续保存结果，降低中断丢数风险 | CSV、JSON |
| ✅ 运行日志 | 自动记录运行过程，便于排查问题 | logs日志文件 |

## 🚀 快速开始

1. 旧版已下架，请前往 [聚合版 Releases](https://github.com/mashukui/youtube_one_spider/releases/) 下载聚合版。
2. 解压后运行对应系统的客户端。
3. 登录软件账号（还没账号？[日卡 29 元起，支付秒开通](#-价格说明)）。
4. 在 `目标视频.xlsx` 中批量填写YouTube视频链接。
5. 点击「开始执行」，等待采集完成。
6. 在软件所在目录查看CSV/JSON结果文件和日志文件。

## 💻 支持系统

| 系统 | 支持情况 |
| --- | --- |
| Windows | 支持，下载 Windows 客户端即可运行 |
| macOS | 支持，下载 macOS 客户端即可运行 |

## 🖼️ 功能展示

### 评论采集

软件提供 GUI 操作界面，可输入 YouTube 视频链接并启动评论采集任务。
<img alt="油管软件v3 3" src="https://github.com/user-attachments/assets/af3caca6-f071-4377-871e-77e3d45a63bb" />


### 数据导出

采集完成后，软件会生成结构化结果文件，便于后续用 Excel、Python、数据库或 BI 工具处理。
<img alt="image" src="https://github.com/user-attachments/assets/928dc2e4-da41-49b0-b205-be4f1e9e5b47" />


## 📊 输出字段

软件会根据采集任务生成对应的 CSV/JSON 文件。字段较多，下面先按数据类型展示主要字段范围；需要完整字段时，可展开查看。

### 评论数据

- 采集信息：视频链接、视频 id、页码或序号
- 评论信息：评论 id、评论内容、评论时间、评论点赞数、评论级别
- 作者信息：作者昵称、作者频道 id、作者频道链接
- 语言信息：评论语言、语言识别结果

<details>
<summary>查看评论完整字段</summary>

视频链接、视频 id、评论 id、评论序号、作者昵称、作者频道 id、作者频道链接、评论时间、评论点赞数、评论级别、评论语言、评论内容

</details>

### 导出文件

- CSV：适合 Excel、WPS、Numbers、Python pandas 等工具继续处理
- JSON：适合程序化处理、数据入库、接口对接和保留结构化数据
- 日志文件：记录采集过程、异常信息和保存路径，便于排查问题

## 🛠️ 技术说明

软件采用 Python 开发，核心模块包括：

| 模块 | 用途 |
| --- | --- |
| tkinter | GUI 软件界面 |
| requests | 接口请求 |
| json | 响应数据解析 |
| pandas | CSV 数据保存 |
| logging | 运行日志记录 |

软件通过接口请求采集数据，不依赖手动复制评论。采集过程中会持续保存结果，便于降低网络异常、账号状态变化或任务中断造成的数据损失。

## 💰 价格说明（旧版已停售）

| 类型 | 使用期限 | 价格 | 适用场景 |
| --- | --- | --- | --- |
| 日卡 | 1 天 | 29 元 | 临时试用、小批量任务 |
| 月卡 | 1 个月 | 149 元 | 短期采集需求 |
| 季卡 | 3 个月 | 349 元 | 中期采集需求 |
| 年卡 | 1 年 | 799 元 | 长期稳定使用 |

聚合版开通入口：https://mgnb.pro/product/youtube

## 🔐 授权规则

- 软件采用账号密码登录（购买后获得手机号和密码），一机一码，一个账号仅支持一台电脑使用。
- 一台电脑仅允许运行一个软件实例，不支持多开。
- 旧版已下架，后续功能请使用 [YouTube 聚合采集软件](https://github.com/mashukui/youtube_one_spider)。

## 🕒 更新日志

| 版本 | 发布日期 | 更新内容 |
|---|---|---|
| v3.4 | 2026-10-16 | 兼容 youtu.be、youtube.com、/shorts/ 等更多链接格式；优化绑定算法，完善一机一码机制；新增网络超时友好提示；单个视频采集失败自动跳过；修复其他已知问题 |
| v3.3 | 2026-03-24 | 新增用户注册入口；修复时间转换报错 |

> 聚合版更新历史见 [Releases](https://github.com/mashukui/youtube_one_spider/releases/)

## ❓ 常见问题

### 换电脑或重装系统后还能用吗？

可以。授权采用一机一码，一个账号绑定一台电脑；如需更换设备，请联系[公众号「老男孩的平凡之路」](https://github.com/mashukui/mashukui/blob/main/wechat2.png)后台申请解绑，处理后即可在新电脑登录使用。

### 软件更新需要重新购买吗？

旧版已下架。旧版安装包仍保留在旧仓库 Releases；新功能请使用 [YouTube 聚合采集软件](https://github.com/mashukui/youtube_one_spider)。

### 是否需要安装 Python？

不需要。软件已打包为桌面客户端，下载对应系统版本后即可运行。

### 是否需要登录YouTube？

不需要。软件通过网页接口实现持续采集，无需登录YouTube账号。

### 采集中断后数据会丢失吗？

软件会在采集过程中增量保存结果。即使中途中断，已完成部分仍会保留在结果文件中。

### 结果文件保存在哪里？

默认保存在软件所在文件夹。`CSV/JSON`文件和日志文件会根据任务生成。

### 支持采集多少评论？

软件已解决反爬问题，可实现持续稳定采集，实际可采集数量与评论区可见数量一致。

### 软件报错怎么办？

请优先查看 `logs` 目录下的日志文件，并在反馈时提供以下信息：

- 软件版本
- 操作系统
- 使用的视频链接
- 设置的采集参数
- 报错截图
- 对应时间段的日志内容

## ⚠️ 合规声明

本软件仅供合法合规的数据分析、学习研究和自有业务场景使用。使用者应自行遵守YouTube服务条款、隐私政策以及所在地法律法规。

请勿将本软件用于以下用途：

- 高频、恶意或破坏性请求
- 未经授权采集、传播或售卖个人敏感信息
- 侵犯平台、频道作者或用户合法权益的行为
- 违反法律法规或平台规则的其他行为

因使用者不当使用造成的风险和责任，由使用者自行承担。

## 📦 获取聚合版

- 聚合版 GitHub Releases：[https://github.com/mashukui/youtube_one_spider/releases/](https://github.com/mashukui/youtube_one_spider/releases/)
- 公众号 `老男孩的平凡之路` 后台回复:`油管`

<img width="573" height="196" alt="二维码-公众号放底部v4" src="https://github.com/user-attachments/assets/bf690fcd-ad81-496a-a6e3-ca14cbf63860" />


---

<p align="center">
更多采集工具（抖音 / 小红书 / 微博 / 蒲公英 / 油管）：<a href="https://mgnb.pro">马哥数据采集工坊</a>
</p>

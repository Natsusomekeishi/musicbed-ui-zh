# Musicbed界面汉化（Tampermonkey）

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.0.3-111111?style=flat-square" alt="版本">
  <img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue?style=flat-square" alt="协议">
  <a href="https://greasyfork.org/zh-CN/scripts/612724"><img src="https://img.shields.io/badge/Greasy%20Fork-612724-fb7299?style=flat-square" alt="Greasy Fork"></a>
</p>

> 为 Musicbed 网站提供界面汉化：导航、筛选分类、歌单、账户、价格页与页脚等常用固定文案，安装后打开网站自动生效。
>
> 作者：**羊阿闹** · GitHub：[Natsusomekeishi](https://github.com/Natsusomekeishi) · B 站：[https://space.bilibili.com/23785358](https://space.bilibili.com/23785358)

## 📌 项目信息

| 项目 | 内容 |
| --- | --- |
| 脚本名称 | Musicbed界面汉化 |
| 脚本标识 | `musicbed-ui-zh` |
| 当前版本 | v1.0.3 |
| 作者 | 羊阿闹 |
| GitHub 仓库 | [musicbed-ui-zh](https://github.com/Natsusomekeishi/musicbed-ui-zh) |
| Greasy Fork | [612724](https://greasyfork.org/zh-CN/scripts/612724) |
| B 站主页 | [羊阿闹](https://space.bilibili.com/23785358) |
| 适用站点 | `www.musicbed.com`、`musicbed.com` |
| 开源协议 | [GPL-3.0-or-later](./LICENSE) |

---

## ✨ 功能

- **界面汉化**：翻译顶部导航、账号菜单、左侧筛选栏（流派 / 情绪 / 艺术家 / 属性 / 乐器 / 高级）、歌单与音效分类、账户与价格页、页脚等常用界面文案
- **动态内容适配**：支持 SPA 路由切换、无限滚动、弹窗与异步渲染内容，新出现的内容会自动补译
- **只翻译界面**：不翻译歌曲名、艺术家名、歌单名等内容，避免把 `Love`、`Home` 这类歌名误翻
- **汉化开关**：页面左下角提供「中 / EN」圆形开关，可随时关闭或重新开启汉化
- **自动避让**：页面底部出现播放栏等固定条时，开关自动上移，不会被遮挡
- **时间文案本地化**：`Updated 1 week ago` → `更新于 1 周前`，`30 days` → `30 天`
- **可自定义词条**：脚本顶部提供全局、界面区域、属性文案三类词条表，可按需补充

## 📦 安装

### 方式一：从 Greasy Fork 安装（推荐）

1. 安装任意用户脚本管理器，例如 [Tampermonkey](https://www.tampermonkey.net/) 或 Violentmonkey。
2. 打开 [Greasy Fork 脚本页](https://greasyfork.org/zh-CN/scripts/612724)，点击「安装此脚本」。
3. 打开 <https://www.musicbed.com/>，脚本自动运行。

### 方式二：从 GitHub 安装

1. 安装任意用户脚本管理器。
2. 点击 [安装脚本](https://raw.githubusercontent.com/Natsusomekeishi/musicbed-ui-zh/main/musicbed-ui-zh.user.js)，在脚本管理器弹窗中点击「安装」。
3. 打开 <https://www.musicbed.com/>，脚本自动运行。

脚本已配置 `@updateURL` / `@downloadURL`，后续版本发布后会在脚本管理器检查更新时自动获取。

### 方式三：手动安装

下载本仓库的 `musicbed-ui-zh.user.js`，拖进浏览器窗口，在脚本管理器弹窗中点击「安装」；也可以在脚本管理器的管理面板中「新建脚本」→ 粘贴脚本全文 → 保存。

## 🧭 使用说明

### 汉化开关

页面左下角有一个圆形小按钮：

- 显示 **中**：汉化已开启
- 点击后页面刷新，按钮变为 **EN**，汉化关闭
- 再点一次重新开启
- 页面底部出现播放栏等固定条时，按钮会自动上移避让，不会被打遮住

### 自定义词条

脚本顶部「词条区」分为三类字典：

| 字典 | 作用 |
| --- | --- |
| `GLOBAL_DICT` | 整句 / 专属短语，页面任意位置精确匹配 |
| `SCOPED_DICT` | 单个单词，只在导航、菜单、筛选栏等界面区域生效 |
| `ATTR_DICT` | 搜索框提示、`title` / `aria-label` 等属性文案 |

补充时注意英文 key 使用小写，整句需与页面文本一致（脚本会自动忽略多余空格和常见标点）。

### 兼容与隐私

- 支持域名：`www.musicbed.com`、`musicbed.com`；不包含 `support.musicbed.com` 帮助中心
- 汉化开关状态保存在 `localStorage` 的 `musicbed-zh-cn:enabled` 中，不请求、不上传任何个人数据
- 不修改网站数据，仅替换页面上的界面文案

## 🛠️ 开发说明

- **入口与调试**：脚本入口 `musicbed-ui-zh.user.js`；控制台可用 `MusicbedZh.rescan()` 立即重扫，`MusicbedZh.dict` 查看三类字典，`MusicbedZh.enabled` 查看开关状态
- **词条结构**：`GLOBAL_DICT` 负责整句与固定短语，`SCOPED_DICT` 限定在导航 / 菜单 / 筛选栏 / 页脚等界面区域，`ATTR_DICT` 处理 `title`、`aria-label`、`placeholder` 等属性
- **匹配规则**：英文 key 统一小写，匹配时忽略多余空格与常见标点；避免在歌曲名、艺术家名、歌单名等区域替换
- **存储与开关**：`localStorage` 键 `musicbed-zh-cn:enabled`，`0` 表示关闭；左下角开关宿主 ID 为 `mb-zh-toggle-host`
- **动态渲染**：使用 `MutationObserver` 监听 React 动态渲染、无限滚动与弹窗，并监听路由变化触发补扫；`SKIP_SELECTOR` 跳过 `translate="no"`、`.notranslate`、可编辑区域与开关自身
- **开关定位**：`getBottomInset()` 探测底部固定栏高度，`placeToggle()` 动态调整按钮底部间距，窗口尺寸变化时重新定位
- **无特权 API**：`@grant none`，仅使用 `localStorage` 与页面 DOM，便于在 Tampermonkey / Violentmonkey 中直接运行

## 📁 文件

- `musicbed-ui-zh.user.js` —— 用户脚本本体
- `README.md` —— 项目说明（开发与维护文档）
- `greasyfork.md` —— Greasy Fork 脚本介绍（发布用）
- `LICENSE` —— GPL-3.0 开源协议全文
## 📝 更新日志

### v1.0.3

- 脚本标题去掉「（羊阿闹）」，统一为「Musicbed界面汉化」
- 左下角「中 / EN」开关自动探测底部固定栏（如播放栏）并上移避让，不再被遮挡
- 开关尺寸与对比度略微提高，更容易看清
- 开关被页面移除时自动补回

### v1.0.2

- 项目中文名改为「Musicbed界面汉化」，英文名改为 `musicbed-ui-zh`（仓库与脚本文件同步更名）
- 脚本头像（`@icon`）改为 Musicbed 官方 Logo

### v1.0.1

- 补充 `@license`、`@updateURL`、`@downloadURL` 等用户脚本元数据，支持脚本管理器自动更新
- 将主页与问题反馈链接指向 GitHub 仓库
- 仓库加入 GPL-3.0 开源协议

### v1.0.0

- 首个公开版本：导航、筛选栏、歌单、账户、价格页、页脚等界面汉化
- 左下角「中 / EN」开关
- 支持 SPA 路由切换与动态内容加载
- 汉化范围明细：
  - 顶部导航：歌曲、音效、歌单、服务、价格、企业版、登录、免费注册等
  - 歌单下拉菜单：流派 / 氛围栏目、全部分类与精选歌单名
  - 左侧筛选栏：流派、情绪、艺术家、属性、乐器、高级，以及展开后的全部选项
  - 筛选状态：收藏、已下载、已授权、最近播放、时间范围等
  - 音效页：环境音 / 设计音效 / 拟音 / 素材音源及全部子分类标签
  - 歌单 / 资料库 / 项目：页签、排序菜单、收藏与项目空状态文案
  - 账户 / 注册：账户侧边栏、注册页文案、密码规则、公司账户引导、Coverage 授权范围弹窗
  - 页面固定文案：首页、音效页、价格页、页脚等
  - 动态时间：`Updated 1 week ago` → `更新于 1 周前`，`30 days` → `30 天`

## 🔒 免责声明

- 支持域名：`www.musicbed.com`、`musicbed.com`，不包含 `support.musicbed.com` 帮助中心
- 与 Musicbed 官方无关，仅供个人学习与浏览便利使用
- 本仓库代码以 [GPL-3.0-or-later](./LICENSE) 协议开源

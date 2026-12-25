# Musicbed界面汉化

> 为 Musicbed 网站提供中文界面：翻译导航、筛选分类、歌单、账户、价格页与页脚等常用固定文案，安装后打开网站自动生效，不翻译歌曲名与艺术家名。

**作者**：[羊阿闹](https://space.bilibili.com/23785358) · **GitHub**：[musicbed-ui-zh](https://github.com/Natsusomekeishi/musicbed-ui-zh) · **Greasy Fork**：[612724](https://greasyfork.org/zh-CN/scripts/612724)

---

## ✨ 功能亮点

- **常用界面汉化**：顶部导航、账号菜单、左侧筛选栏、歌单与音效分类、账户与注册、价格页、页脚等统一翻译为中文
- **只翻译界面文案**：不翻译歌曲名、艺术家名、歌单名等内容，避免把 `Love`、`Home` 这类歌名误翻
- **动态内容自动补译**：支持 SPA 路由切换、无限滚动、弹窗与异步渲染内容，新出现的内容自动翻译
- **左下角「中 / EN」开关**：随时关闭或重新开启汉化，点击后刷新页面生效
- **开关自动避让**：页面底部出现播放栏等固定条时，开关自动上移，不会被遮挡
- **动态时间本地化**：`Updated 1 week ago` → `更新于 1 周前`，`30 days` → `30 天`
- **支持自定义词条**：脚本顶部提供全局、筛选区域、属性文案三类词条表，可按需补充

## 📦 安装

1. 安装任意用户脚本管理器，例如 [Tampermonkey](https://www.tampermonkey.net/) 或 Violentmonkey。
2. 打开 [Greasy Fork 脚本页](https://greasyfork.org/zh-CN/scripts/612724)，点击「安装此脚本」。
3. 打开 <https://www.musicbed.com/>，页面自动显示中文。

也可以从 [GitHub 安装脚本](https://raw.githubusercontent.com/Natsusomekeishi/musicbed-ui-zh/main/musicbed-ui-zh.user.js)，或下载 `musicbed-ui-zh.user.js` 手动拖入浏览器安装。脚本已配置自动更新地址，后续版本可在脚本管理器中检查更新。

## ⚙️ 使用说明

### 汉化开关

页面左下角有一个圆形小按钮：

- 显示 **中**：汉化已开启
- 点击后页面刷新，按钮变为 **EN**，汉化关闭
- 再点一次重新开启
- 页面底部出现播放栏等固定条时，按钮会自动上移避让

### 翻译范围

- 顶部导航与账号菜单：歌曲、音效、歌单、服务、价格、企业版、登录、注册等
- 歌单下拉菜单：流派 / 氛围栏目、全部分类与精选歌单名
- 左侧筛选栏：流派、情绪、艺术家、属性、乐器、高级及展开后的选项；筛选状态与时间范围
- 音效页：环境音 / 设计音效 / 拟音 / 素材音源及子分类标签
- 歌单 / 资料库 / 项目：页签、排序菜单、收藏与空状态文案
- 账户 / 注册：账户侧边栏、注册页文案、密码规则、公司账户引导、Coverage 授权范围弹窗
- 页面固定文案与页脚；动态时间文案

### 自定义词条

脚本顶部「词条区」分为三类字典：

| 字典 | 作用 |
| --- | --- |
| `GLOBAL_DICT` | 整句 / 专属短语，页面任意位置精确匹配 |
| `SCOPED_DICT` | 单个单词，只在导航、菜单、筛选栏等界面区域生效 |
| `ATTR_DICT` | 搜索框提示、`title` / `aria-label` 等属性文案 |

补充时英文 key 使用小写，整句需与页面文本一致（脚本会自动忽略多余空格和常见标点）。

## 🧩 兼容与适配

- 适用站点：`www.musicbed.com`、`musicbed.com`
- 不包含 `support.musicbed.com` 帮助中心
- 兼容 Tampermonkey、Violentmonkey 等常见用户脚本管理器
- 仅使用页面 DOM 与 `localStorage`，无需额外权限
- 不修改网站数据，仅替换界面文案；不翻译歌曲名、艺术家名、歌单名等用户内容

## 📝 更新日志

### v1.0.3

- 脚本标题去掉「（羊阿闹）」，统一为「Musicbed界面汉化」
- 左下角「中 / EN」开关自动探测底部固定栏（如播放栏）并上移避让，不再被遮挡
- 开关尺寸与对比度略微提高，更容易看清
- 开关被页面移除时自动补回

### v1.0.2

- 项目中文名改为「Musicbed界面汉化」，英文名改为 `musicbed-ui-zh`
- 脚本头像（`@icon`）改为 Musicbed 官方 Logo

### v1.0.1

- 补充 `@license`、`@updateURL`、`@downloadURL` 等元数据，支持自动更新
- 主页与问题反馈链接指向 GitHub 仓库；仓库加入 GPL-3.0 开源协议

### v1.0.0

- 首个公开版本：导航、筛选栏、歌单、账户、价格页、页脚等界面汉化
- 左下角「中 / EN」开关；支持 SPA 路由切换与动态内容加载

## 🔒 隐私与说明

- 脚本仅在本地运行，不请求、不上传任何个人数据
- 汉化开关状态保存在浏览器本地 `localStorage`（`musicbed-zh-cn:enabled`）
- 与 Musicbed 官方无关，仅供个人学习与浏览便利使用
- 本脚本以 [GPL-3.0-or-later](https://github.com/Natsusomekeishi/musicbed-ui-zh/blob/main/LICENSE) 协议开源

## 🔗 相关链接

- [GitHub 仓库](https://github.com/Natsusomekeishi/musicbed-ui-zh)
- [问题反馈](https://github.com/Natsusomekeishi/musicbed-ui-zh/issues)
- [作者 B 站主页](https://space.bilibili.com/23785358)

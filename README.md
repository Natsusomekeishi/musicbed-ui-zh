# Musicbed界面汉化（Tampermonkey）

> 适用于任意用户脚本管理器的 Musicbed 界面汉化脚本（Tampermonkey、Violentmonkey 等均可）。
> 作者：**羊阿闹** · B 站：<https://space.bilibili.com/23785358>

安装后打开 [musicbed.com](https://www.musicbed.com/) 自动生效，无需额外操作。

## 项目信息

| 项目 | 内容 |
| --- | --- |
| 脚本名称 | Musicbed界面汉化 |
| 英文名 | `musicbed-ui-zh` |
| 当前版本 | v1.0.3 |
| 作者 | 羊阿闹 |
| GitHub 仓库 | <https://github.com/Natsusomekeishi/musicbed-ui-zh> |
| Greasy Fork | <https://greasyfork.org/zh-CN/scripts/612724> |
| B 站主页 | <https://space.bilibili.com/23785358> |
| 脚本图标 | Musicbed 官方 Logo（`@icon`） |
| 开源协议 | [GPL-3.0-or-later](./LICENSE) |

---

## 功能

- 汉化 Musicbed 网站界面的常用英文文案，涵盖导航、筛选、歌单、账户、价格页与页脚等
- 页面左下角提供「中 / EN」开关，可随时关闭或重新开启汉化
- 支持 SPA 路由切换与动态加载内容
- 只翻译界面文案，不翻译歌曲名、艺术家名、歌单名等内容，避免把 `Love`、`Home` 这类歌名误翻

## 安装

### 方式一：从 Greasy Fork 安装（最省事）

1. 安装任意用户脚本管理器，例如 [Tampermonkey](https://www.tampermonkey.net/) 或 Violentmonkey。
2. 打开 [Greasy Fork 脚本页](https://greasyfork.org/zh-CN/scripts/612724)，点击「安装此脚本」。
3. 打开 <https://www.musicbed.com/>，脚本自动运行。

### 方式二：从 GitHub 安装

1. 安装任意用户脚本管理器，例如 [Tampermonkey](https://www.tampermonkey.net/) 或 Violentmonkey。
2. 点击 [安装脚本](https://raw.githubusercontent.com/Natsusomekeishi/musicbed-ui-zh/main/musicbed-ui-zh.user.js)，在脚本管理器弹窗中点击「安装」。
3. 打开 <https://www.musicbed.com/>，脚本自动运行。

脚本已配置 `@updateURL` / `@downloadURL`，后续版本发布后会在脚本管理器检查更新时自动获取。

### 方式三：手动安装

下载本仓库的 `musicbed-ui-zh.user.js`，拖进浏览器窗口，在脚本管理器弹窗中点击「安装」。
也可以在脚本管理器的管理面板中「新建脚本」→ 粘贴脚本全文 → 保存。

## 开关

页面左下角有一个圆形小按钮：

- 显示 **中**：汉化已开启
- 点击后页面刷新，按钮变为 **EN**，汉化关闭
- 再点一次重新开启
- 页面底部出现播放栏等固定条时，按钮会自动上移避让，不会被打遮住

## 自定义词条

脚本顶部「词条区」分为：

| 字典 | 作用 |
| --- | --- |
| `GLOBAL_DICT` | 整句 / 专属短语，页面任意位置精确匹配 |
| `SCOPED_DICT` | 单个单词，只在导航、菜单、筛选栏等界面区域生效 |
| `ATTR_DICT` | 搜索框提示、`title` / `aria-label` 等属性文案 |

补充时注意英文 key 使用小写，整句需与页面文本一致（脚本会自动忽略多余空格和常见标点）。

## 文件

- `musicbed-ui-zh.user.js` —— 用户脚本本体
- `README.md` —— 安装、使用与自定义说明
- `LICENSE` —— GPL-3.0 开源协议全文

## 更新日志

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

## 说明

- 支持域名：`www.musicbed.com`、`musicbed.com`
- 不包含 `support.musicbed.com` 帮助中心
- 与 Musicbed 官方无关，仅供个人学习与浏览便利使用
- 本仓库代码以 [GPL-3.0-or-later](./LICENSE) 协议开源

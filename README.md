# Firefox Chrome 自定义主题说明

## 项目简介

这套配置基于 Lepton 风格主题，并额外加入了对 Tree Style Tab 的侧边栏标签页适配，以及一组自定义 SVG 图标资源对右键菜单优化显示。

## Screenshots

![Startup Page](screenshots/startup_page.png)

## 目录结构

```text
chrome/
├── README.md
├── userChrome.css
├── userContent.css
├── css/
│   ├── leptonChrome.css
│   ├── leptonContent.css
│   └── treeStyleTabs.css
├── icons/
│   └── *.svg
└── LEPTON/
```

## 核心文件说明

### `userChrome.css`

这是 Firefox 浏览器界面样式的入口文件，主要负责：

- 引入主界面主题文件 `css/leptonChrome.css`
- 引入 Tree Style Tab 适配文件 `css/treeStyleTabs.css`
- 预留少量本地自定义样式位置

大部分样式逻辑都在被导入的 CSS 文件中。

### `userContent.css`

这是 Firefox 内容区域样式的入口文件，主要负责：

- 引入 `css/leptonContent.css`
- 预留内容页面级别的后续自定义位置

它主要影响 Firefox 内置页面和部分浏览器原生内容组件，而不是普通网站本身。

### `css/leptonChrome.css`

这是项目里最核心、体量最大的样式文件，负责浏览器主界面的视觉重写。

主要覆盖了以下方面：

- 浏览器菜单、右键菜单、弹出面板的外观
- 菜单项图标、勾选状态、阴影、圆角、间距等细节
- Firefox 原生 UI 变量和交互态样式
- 基于 Firefox 偏好项的可选主题行为

这个文件可以理解为整个主题系统的主体，实现了浏览器 chrome UI 的大部分美化效果。

### `css/leptonContent.css`

这个文件负责 Firefox 内容区域和内置页面的样式调整，主要包括：

- `about:preferences` 页面兼容和布局修正
- `about:addons`、`about:policies` 等页面的细节优化
- Firefox 原生音频、视频播放器控件样式改造
- 播放器按钮、进度条、尺寸、全屏图标等视觉调整

### `css/treeStyleTabs.css`

这个文件用于适配 Tree Style Tab 等侧边栏标签页工作流，当前配置里可以看到几类明显的定制：

- 隐藏或折叠原生顶部标签栏
- 隐藏 Tree Style Tab 侧边栏头部
- 调整侧边栏分隔线宽度和边距
- 去掉侧边栏面板边框、阴影和背景
- 调整标签项边距和标签栏背景
- 隐藏部分右键菜单中的发送相关项目
- 在扩展页面中隐藏地址栏身份信息区域

### `icons/`

这个目录存放项目使用的 SVG 图标资源, 主要用于：

- 菜单项图标替换
- 标签页相关操作图标
- 下载、书签、历史、同步等浏览器功能图标
- 播放器控件图标
- 面板和按钮图标

这些图标会被 `leptonChrome.css` 或 `leptonContent.css` 通过 `url(...)` 的方式引用。

## 如何启用 `userChrome.css`

如果 Firefox 默认没有加载这些样式，需要先开启浏览器对自定义样式表的支持。

### 1. 打开配置页

在地址栏输入：

```text
about:config
```

然后接受风险提示。

### 2. 打开样式表开关

搜索下面这个配置项：

```text
toolkit.legacyUserProfileCustomizations.stylesheets
```

把它设置为：

```text
true
```

这个开关决定 Firefox 是否加载用户配置目录中的 `userChrome.css` 和 `userContent.css`。

### 3. 确认文件位置正确

这两个入口文件需要放在当前 Firefox 配置目录下的 `chrome/` 目录中，例如：

```text
<Firefox Profile>/chrome/userChrome.css
<Firefox Profile>/chrome/userContent.css
```

当前这个项目本身就位于某个 Firefox profile 下的 `chrome` 目录中，因此目录位置已经符合要求。

### 4. 重启 Firefox

修改完成后，通常需要完全关闭并重新启动 Firefox，样式才会重新加载。

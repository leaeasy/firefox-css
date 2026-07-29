# Firefox Chrome 自定义主题说明

## 项目简介

这个目录不是常规 Web 或应用程序项目，而是 Firefox 的 `chrome` 自定义配置目录。

它的主要用途是通过 `userChrome.css` 和 `userContent.css` 改写 Firefox 浏览器界面与内置页面的样式，实现浏览器主题、美化和交互布局调整。

从当前文件结构和内容来看，这套配置基于 Lepton 风格主题，并额外加入了对 Tree Style Tab 的侧边栏标签页适配，以及一组自定义 SVG 图标资源。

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

这个文件本身内容不多，更像一个总入口。实际的大部分样式逻辑都在被导入的 CSS 文件中。

### `userContent.css`

这是 Firefox 内容区域样式的入口文件，主要负责：

- 引入 `css/leptonContent.css`
- 预留内容页面级别的后续自定义位置

它主要影响 Firefox 内置页面和部分浏览器原生内容组件，而不是普通网站本身。

### `css/leptonChrome.css`

这是项目里最核心、体量最大的样式文件，负责浏览器主界面的视觉重写。

从现有内容来看，它主要覆盖了以下方面：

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

它的职责偏向“浏览器内置页面和组件美化”，而不是主工具栏或标签栏。

### `css/treeStyleTabs.css`

这个文件用于适配 Tree Style Tab 等侧边栏标签页工作流，当前配置里可以看到几类明显的定制：

- 隐藏或折叠原生顶部标签栏
- 隐藏 Tree Style Tab 侧边栏头部
- 调整侧边栏分隔线宽度和边距
- 去掉侧边栏面板边框、阴影和背景
- 调整标签项边距和标签栏背景
- 隐藏部分右键菜单中的发送相关项目
- 在扩展页面中隐藏地址栏身份信息区域

这说明当前配置明显偏向“垂直标签页 + 侧边栏管理”这种浏览习惯。

### `icons/`

这个目录存放项目使用的 SVG 图标资源。

从文件名可以看出，这些图标主要用于：

- 菜单项图标替换
- 标签页相关操作图标
- 下载、书签、历史、同步等浏览器功能图标
- 播放器控件图标
- 面板和按钮图标

这些图标会被 `leptonChrome.css` 或 `leptonContent.css` 通过 `url(...)` 的方式引用。

### `LEPTON/`

当前仅从目录结构可以判断这是与 Lepton 主题相关的资源目录。

如果后续要继续整理项目，可以进一步查看这个目录中是否包含：

- 原始主题文件
- 配置说明
- 主题资源备份
- 上游同步内容

## 当前项目主要实现的效果

结合现有 CSS 内容，这套配置主要实现了以下定制目标：

- 重绘 Firefox 原生浏览器界面
- 优化菜单、面板、弹窗的视觉风格
- 调整 `about:` 系列内置页面样式
- 美化浏览器自带音频和视频播放器
- 引入自定义 SVG 图标替换默认图标
- 适配 Tree Style Tab 的侧边栏标签页布局
- 隐藏部分不常用的右键菜单项和界面元素

## 适合的使用场景

这个项目适合以下需求：

- 希望深度自定义 Firefox 外观
- 使用 Tree Style Tab 或类似垂直标签页扩展
- 希望统一浏览器面板、菜单和播放器视觉风格
- 希望在 Firefox 配置目录中集中维护个人主题

## 如何理解这个项目

可以把它理解为一套“个人 Firefox UI 主题工程”，而不是传统意义上的程序项目。

它没有前后端业务逻辑，也没有应用路由、接口或数据库；核心工作都围绕 CSS 定制和静态图标资源组织展开。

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

如果只是小范围调试，也可以尝试：

- 关闭所有 Firefox 窗口后重新打开
- 或使用浏览器/桌面环境支持的完整重启方式

### 5. 验证是否生效

启用成功后，通常可以从以下现象判断：

- 浏览器标签栏、菜单、面板外观发生变化
- Tree Style Tab 相关侧边栏布局被调整
- `about:` 页面或播放器样式与默认 Firefox 不同

如果没有生效，优先检查：

1. `toolkit.legacyUserProfileCustomizations.stylesheets` 是否为 `true`
2. 文件是否真的放在当前使用中的 profile 目录下
3. 文件名是否完全正确，区分大小写
4. Firefox 是否已经完整重启

## 后续维护建议

如果后续要继续维护这个目录，建议重点关注以下文件：

1. `userChrome.css`
2. `userContent.css`
3. `css/treeStyleTabs.css`
4. `css/leptonChrome.css`
5. `css/leptonContent.css`

其中：

- 想加少量自定义规则时，优先放到 `userChrome.css` 或 `userContent.css`
- 想调整主题主体行为时，查看 `leptonChrome.css` 和 `leptonContent.css`
- 想调整垂直标签页体验时，重点修改 `treeStyleTabs.css`

## 总结

这个项目的本质是一套 Firefox 浏览器界面主题与样式定制配置。

它以 Lepton 风格为基础，结合 Tree Style Tab 侧边栏标签方案和一组自定义图标，对 Firefox 的主界面、内置页面和媒体控件做了较深入的视觉改造。

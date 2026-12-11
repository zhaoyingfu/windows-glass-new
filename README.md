<img width="2314" height="869" alt="alt+tab" src="https://github.com/user-attachments/assets/c8bd7b98-9729-44a8-a200-be87853b3b85" /># Wind Glass — Windows 11 毛玻璃悬浮 Dock 任务栏主题

一个基于 [Windhawk](https://windhawk.net/) 的 [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) 模块的自定义主题：把 Windows 11 任务栏变成一个悬浮、圆角、带实时背景模糊的 macOS Dock 风格玻璃任务栏，并统一美化托盘、弹层、Alt+Tab 等相关界面。
灵感来源于 [WindowGlass theme for Windows 11 Taskbar Style](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/tree/main/Themes/WindowGlass)

<img width="2037" height="194" alt="taskbar" src="https://github.com/user-attachments/assets/1dfc129f-5134-40da-a72f-afeb60ae8f25" />


<img width="463" height="352" alt="tray" src="https://github.com/user-attachments/assets/d53962af-a9cf-4223-a629-678c942d3a1d" />

<img width="2314" height="869" alt="alt+tab" src="https://github.com/user-attachments/assets/ec859074-ac4d-4bae-aa0e-c0c19430a196" />


## 特性

- **悬浮 Dock 布局**：任务栏脱离屏幕边缘悬浮显示，圆角 + 白色渐变高光描边；自动居中并限制最大宽度（`TaskbarFrameMaxWidth`），图标随布局变化平滑重排（`RepositionThemeTransition`）。
- **毛玻璃质感**：通过 `WindhawkBlur` 实现实时背景模糊，内置 `Glass / Frosted / Acrylic` 三档模糊预设，颜色取自系统主题资源，自动跟随深浅色模式。
- **玻璃化托盘**：托盘与时钟区域为独立圆角玻璃面板；隐藏图标箭头、通知图标、通知中心按钮、Copilot 图标统一为圆角胶囊悬停样式。
- **极简时钟**：仅显示时间（隐藏日期），使用 `vivo Sans EN VF` 字体。
- **全套弹层玻璃化**：任务栏右键菜单、跳转列表、悬停弹出层、任务栏 Tooltip、溢出弹窗、Snap 布局气泡（Snap Bar / Snap Picker）、Alt+Tab 切换器与虚拟桌面栏，统一采用玻璃背景 + 渐变描边 + 大圆角。
- **细节打磨**：任务栏空白区域点击穿透（`clickThroughTaskbar`）、任务按钮圆角化、搜索框胶囊化（文案改为 "Search"）、“显示桌面”按钮可见、小组件入口与图标区之间添加细分隔线。
- **停靠方向适配**：通过 `@DockingStates` 相关样式对底部 / 左侧 / 右侧停靠做了基本适配（垂直停靠时托盘布局逻辑自动切换）；主题以底部悬浮 Dock 为主要设计目标。

## 环境要求

| 项目 | 说明 |
| --- | --- |
| 系统 | Windows 11（支持范围以 Taskbar Styler 模块为准） |
| Windhawk | 从 [官网](https://windhawk.net/) 下载安装 |
| 模块 | 安装并启用 [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) |
| 字体（可选） | 时钟与搜索框使用 `vivo Sans EN VF`，未安装时自动回退到系统默认字体 |

## 安装

1. 安装 Windhawk，在 Windhawk 中安装并启用 **Windows 11 Taskbar Styler** 模块。
2. 打开该模块的 **Settings（设置）** 页面。
3. 导入主题 `windows-glass-new.yaml` 的全部内容：
   - **推荐**：使用 Windhawk 较新版本提供的模块设置文本导入功能（设置页中的 Import / 导入入口），直接粘贴 YAML 全文；
   - 若你的版本没有文本导入入口，可按下表将 YAML 各节逐项填入对应设置项（条目较多，建议对照 YAML 复制粘贴）。
4. 保存设置后任务栏会自动重载；若个别样式未刷新，可在任务管理器中重启“Windows 资源管理器”，或在 Windhawk 中重新启用该模块。

| YAML 节 | 对应模块设置 |
| --- | --- |
| `styleConstants` | Style constants（样式常量） |
| `controlStyles` | Control styles（控件样式） |
| `themeResourceVariables` | Resource variables（资源变量，本主题为空） |
| `clickThroughTaskbar: true` | Click through taskbar（任务栏空白区域点击穿透） |

> 界面入口可能随 Windhawk 版本略有差异，请以你安装版本的实际设置页为准。

## 自定义

常用外观参数集中在 `styleConstants` 中，修改后保存即可生效：

| 常量 | 默认值 | 作用 |
| --- | --- | --- |
| `Background` | `$Glass` | 通用玻璃背景，可换成 `$Frosted` / `$Acrylic` 获得更强的磨砂 / 模糊效果 |
| `Glass` | BlurAmount=5 | 玻璃档模糊强度 |
| `Frosted` / `Acrylic` | 20 / 30 | 磨砂、亚克力档模糊强度 |
| `TaskbarBackground` | BlurAmount=20, TintOpacity=0.15 | Dock 本体的背景模糊与着色浓度 |
| `TaskbarCornerRadius` | 10 | 任务栏（Dock）圆角 |
| `CornerRadius` | 25 | Alt+Tab、弹出层等大面板圆角 |
| `TaskbarFrameMaxWidth` | 1895 | Dock 最大宽度，可按屏幕分辨率调整 |
| `BorderBrush` | 白色渐变 | 边框高光，可修改 `GradientStop` 的颜色与透明度 |

其他常见修改：

- **显示日期**：删除 `TextBlock#DateInnerTextBlock` 条目中的 `Visibility=Collapsed`（该条目已按隐藏状态预留了字号与位移）。
- **搜索框文案**：修改 `TextBlock#SearchBoxTextBlock ...` 条目中的 `Text=Search`。
- **时钟字体**：将 `FontFamily=vivo Sans EN VF` 替换为本机已安装的字体。
- **强调色**：`ElementSysColor` ~ `ElementSysColor4` 预留了系统强调色画刷（`SystemAccentColorLight/Dark*`），自定义控件样式时可直接引用。
- **预留参数**：`Height`、`BorderBrush2`、`ElementBG`、`ElementCornerRadius` 等常量当前样式未直接引用，属于预留配置，可自行取用。

## 说明与常见问题

- 模糊与配色基于系统主题资源（`SystemChrome*Color`），会随系统深浅色模式变化；本文效果图基于深色壁纸。
- Windows 更新可能改变任务栏 XAML 结构，导致个别样式失效；请保持 Windhawk 与模块为最新版本，必要时在模块页面反馈。
- 垂直停靠（左侧 / 右侧）仅做了基础适配，细枝末节可能需要自行微调。
- 若导入后无效果：确认模块处于启用状态、`Theme` 设置未覆盖为其他主题，并重启资源管理器。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `windows-glass-new.yaml` | 主题文件 |
| `wind-glass-new.png` | 效果图 |

## 致谢

- [Windhawk](https://windhawk.net/) — Ramen Software
- [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) — m417z
-  [WindowGlass theme for Windows 11 Taskbar Style](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/tree/main/Themes/WindowGlass)

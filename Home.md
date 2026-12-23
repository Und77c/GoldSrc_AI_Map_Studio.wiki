**简体中文** · [English](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/User-guide) · [Русский](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE) · [项目介绍](https://github.com/Und77c/GoldSrc_AI_Map_Studio)

# GAMS 使用入门

**[下载 Beta 25](https://github.com/Und77c/GoldSrc_AI_Map_Studio/releases/tag/v0.1.0-beta.25)**　64 位 Windows 可用 x64 包，内含 SDHLT 和 HLTools。32 位 Windows 请用 x86 包，内含 SDHLT。

**便携版入门**　将发布包完整解压，打开 `gams.exe`。在欢迎页点「加载地图」（Ctrl+O）选择已有地图，或点「新建地图」（Ctrl+N）创建一张空白地图。取消选择文件会回到欢迎页。下方的示例房间和合成编译器随源码和测试构建提供。

## 按手头的文件开始

| 手头有什么 | 第一步 | 接下来 |
| --- | --- | --- |
| MAP 源文件 | 按 Ctrl+O 打开，按 F5 试走，Esc 返回 | [保存、另存和备份](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E7%A8%8B%E4%B8%8E%E5%B7%A5%E5%85%B7#文件菜单打开哪一种文件) |
| 编译好的 GoldSrc BSP v30 | 按 Ctrl+O 打开只读的三维视图，双击实体定位 | [把实体复制到 MAP](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91#从-bsp-复制实体到-map) · [查看叶区排名](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BC%96%E8%AF%91%E5%99%A8%E6%89%8B%E5%86%8C#候选世界面最多的叶区) |
| 工程文件 | 选「文件 → 打开工程…」，打开 `project.gams` | [检查资源目录](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BA%B9%E7%90%86%E4%B8%8E%E8%B5%84%E6%BA%90#定位资源文件) · [第一次编译](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BC%96%E8%AF%91%E5%99%A8%E6%89%8B%E5%86%8C) |
| 还没有文件 | 按 Ctrl+N 新建地图，按 Shift+B 绘制固体 | [创建固体和实体](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91#创建固体和实体) · [连接按钮和门](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91#在-map-中编辑实体关联图) |

**常用操作**　[复制整条关联链](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91#实体仓库) · [特殊粘贴预览](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91#选中移动和复制) · [自制地形](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91#自制地形) · [F9 选项](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BC%96%E8%AF%91%E5%99%A8%E6%89%8B%E5%86%8C#f9-选项对照) · [编译参数](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BC%96%E8%AF%91%E5%99%A8%E6%89%8B%E5%86%8C#编译参数对照表)

## 手册目录

- [工程、设置与工具页面](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E7%A8%8B%E4%B8%8E%E5%B7%A5%E5%85%B7)
- [对象编辑与地图检查](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91)
- [看图、行走与窗口布局](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E8%A7%86%E5%9B%BE%E4%B8%8E%E7%AA%97%E5%8F%A3)
- [纹理与资源](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BA%B9%E7%90%86%E4%B8%8E%E8%B5%84%E6%BA%90)
- [工具栏：认图标，找操作](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E5%85%B7%E6%A0%8F)
- [GAMS 编译器手册](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BC%96%E8%AF%91%E5%99%A8%E6%89%8B%E5%86%8C)
- [常用快捷键速查](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%BF%AB%E6%8D%B7%E9%94%AE)

GoldSrc AI Map Studio（GAMS）把地图源文件、纹理和编译工具放在同一个工作流程里。一张地图通常从 `MAP` 开始。编译器读取它，生成游戏使用的 `BSP`。如果别人给你的是编译好的 BSP，可以直接到「工具 → 编译与检查 → BSP 检查器」查看。

使用 Beta 21 或更高版本时，可从「帮助 → 检查更新…」升级到 Beta 25。先保存地图，再选择「重启并安装更新」。

**最近打开的地图**　单击列表中的地图就能打开。同名文件可用下方的文件夹区分。列表最多保留 10 张地图，新建地图首次保存后才会出现。点右侧的「×」只移除记录，地图文件仍在原处。关闭最后一张地图时，GAMS 会自动返回欢迎页并刷新列表。

也可以把一个或多个 `.map` 文件从资源管理器拖到欢迎页、地图视图或标签栏。每张地图单独打开，再拖入同一文件会切回已有标签，保留未保存的修改。把 MAP 文件拖到 `gams.exe` 图标上可以直接启动并加载。

在 GAMS 中按 **F1** 打开内置手册。窗口放不下全部章节标签时，搜索框下方会显示章节下拉框。用它切换章节，或按 **Ctrl+F** 搜索。

## 按菜单找章节

在地图页按 **F2 → 常规 → 外观 → 语言 / Language**，可选择简体中文、英语、俄语、日语或韩语。选择后界面和手册会立即切换，当前章节保留，文字会按窗口宽度换行。「应用」或「确定」会保存选择，「取消」会恢复最近保存的语言。

想查一个具体操作，可在内置手册顶部输入菜单名、工具名或快捷键。结果会列出所在章节和正文片段。单击一条结果，手册会翻到对应段落或表格行，并选中匹配文字。按 Ctrl+F 可回到搜索框换词，按 Enter 打开当前结果，点搜索框右侧的清除按钮可收起结果。

点击下表中的章节名可打开对应的 Wiki 页面。想知道某个图标的作用，打开[工具栏](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E5%85%B7%E6%A0%8F)；想按键盘操作，打开[快捷键速查](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%BF%AB%E6%8D%B7%E9%94%AE)。

| 主窗口菜单 | 对应章节 | 在那里可以查什么 |
| --- | --- | --- |
| 文件 | [工程与工具](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E7%A8%8B%E4%B8%8E%E5%B7%A5%E5%85%B7) | 打开地图或工程、另存副本、再次导出 |
| 编辑 | [对象编辑](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91) | 选择、复制、变换、分组、撤销 |
| 地图 | [对象编辑](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%AF%B9%E8%B1%A1%E7%BC%96%E8%BE%91) | 查找实体、查看模型负载、打开整张地图的属性 |
| 视图 | [视图与窗口](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E8%A7%86%E5%9B%BE%E4%B8%8E%E7%AA%97%E5%8F%A3)／[纹理与资源](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BA%B9%E7%90%86%E4%B8%8E%E8%B5%84%E6%BA%90) | 居中选区、行走预览、载入纹理和导入图片 |
| 编译 | [编译器手册](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BC%96%E8%AF%91%E5%99%A8%E6%89%8B%E5%86%8C) | 运行地图、保存编译选项、取消和导出消息 |
| 工具 | [工程与工具](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E7%A8%8B%E4%B8%8E%E5%B7%A5%E5%85%B7)／[纹理与资源](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BA%B9%E7%90%86%E4%B8%8E%E8%B5%84%E6%BA%90) | 配置 GAMS、编译与检查、各类资源浏览器 |
| 扩展 | [工程与工具](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E7%A8%8B%E4%B8%8E%E5%B7%A5%E5%85%B7) | 连接 MCP 服务 |
| 窗口 | [视图与窗口](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E8%A7%86%E5%9B%BE%E4%B8%8E%E7%AA%97%E5%8F%A3) | 切换视图、找回面板、保存布局 |
| 帮助 | [工程与工具](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E5%B7%A5%E7%A8%8B%E4%B8%8E%E5%B7%A5%E5%85%B7) | 打开手册、查看操作统计 |

## 用示例房间走一遍

以下步骤需要源码和测试构建中的模拟编译器。使用便携版编译自己的 MAP 时，请按[编译器手册](https://github.com/Und77c/GoldSrc_AI_Map_Studio/wiki/%E7%BC%96%E8%AF%91%E5%99%A8%E6%89%8B%E5%86%8C)选择实际工具组。

1. 双击 `Start-GAMS.cmd`，选「文件 → 打开工程…」，打开项目附带的 [`tests/fixtures/room/project.gams`](https://github.com/Und77c/GoldSrc_AI_Map_Studio/blob/main/tests/fixtures/room/project.gams)。其中的 MAP 是房间的形状和实体，WAD 是配套的纹理包。
2. 在地图页按 **F2**，进入「游戏配置 → 编译器 → 高级工具组设置…」。练习时，主工具组选「合成测试编译器」，可执行文件目录选含有 `gams_mock_csg.exe` 等四个模拟程序的文件夹，例如 `build_release/Release`。点「确定」保存并返回地图。
3. 回到地图页按 **F9**，在普通模式将 CSG、BSP、VIS、LIGHT 都选为「正常」，清除「仅编译可见对象」和「编译成功后启动游戏测试」，点「开始编译」。下方的编译消息会显示当前步骤。
4. 打开「工具 → 编译与检查 → 编译历史」，选中刚才的记录。成功时可在这次构建目录找到 `level.bsp`；失败时点「查看阶段日志…」，从第一个报错的阶段查起。

## 我该打开哪个页面？

| 想做的事 | 入口 |
| --- | --- |
| 确认工程使用的 MAP 和资源 | 工具 → 工程浏览器 |
| 核对本机编译工具 | 工具 → 编译工具检测 |
| 选择磁盘文件、当前草稿或历史快照作为输入 | 工具 → 编译与检查 → 编译工作台 |
| 比较两次编译、查看日志或检查结果 | 工具 → 编译与检查 → 编译历史。按住 Ctrl 选两条可比较，双击一条可打开检查报告 |

点回地图继续编辑，也可以按 **F2** 关闭当前工具窗口。在程序中按 **F1** 可再次打开内置手册。切到「编译器手册」可查看每一阶段的作用、怎样只重算一部分，以及如何找到要分发的纹理。

# SunValley1904x
## 还你一个真正的 Windows 10 21H2 Sun Valley 体验

效果图预览：
![SunValley1904x](Image/MainDesktop.png)

目前包含：
- 全局系统图标（横竖两种文件夹风格）
- 系统设置 UWP 图标
- 无线显示器（连接） UWP 图标
- Windows 安全中心 UWP 图标
- 去除开始菜单的"系统"标签

未来计划实现：
- 任务栏搜索按钮回归 Windows 10 样式图标
- Edge Legacy UWP 图标
- Windows 沙盒 UWP 图标
- OOBE 界面美化
- Realtek Audio Console UWP 图标

仅适用于1904x版本，在19045.6033上测试通过

注意：使用PE替换到对应的目录
系统设置、安全中心需要在开始菜单图标右键，更多，应用设置，重置，即可显示新图标
无线显示器（连接）需要Powershell执行 Add-appxpackage -register "C:\Windows\SystemApps\Microsoft.PPIProjection_cw5n1h2txyewy\AppxManifest.xml" -disabledevelopmentmode 命令


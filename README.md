# Lumen Coast

面向 Windows 11 x64 的桌面工具。把常用的应用放到底部 Dock，网络、声音、电池和系统托盘放到顶栏，桌面文件继续交给资源管理器管理。

[下载最新版本](https://github.com/Meowsra/LumenCoast/releases/latest) · [更新记录](https://github.com/Meowsra/LumenCoast/releases) · [反馈问题](https://github.com/Meowsra/LumenCoast/issues)

## 开始使用

1. 从 Release 的 Assets 下载 x64 MSI。需要离线转发时，可选择带中文说明和校验值的 ZIP。
2. 双击 MSI，确认安装到当前账户。登录启动默认开启，可在安装时取消勾选。
3. 点「启动桌面」。在顶栏左侧的系统菜单选择「桌面与壁纸」或「Dock 设置」。

软件处于测试阶段，安装包暂未使用 Windows 代码签名证书。请保留 Windows 安全检查。如果系统或组织策略阻止安装，请停止安装并反馈。GitHub 自动生成的 Source code 压缩包只包含这个发布仓库的文档。

## 常用操作

| 功能 | 使用方式 |
|---|---|
| 启动台 | 单按 Win 或点 Dock 中的开始图标。输入应用名即可搜索。Win + S 保留 Windows 搜索。 |
| 桌面 | 在「桌面与壁纸」选择山水极光、流光海岬或雪峰映湖，也可导入本地图片和视频。|
| 声波 | 动效在本机分析播放设备输出，不使用麦克风，不录制或上传音频。 |
| 回到 Windows | 在开始菜单搜索「退出 Lumen Coast」，或在「Lumen Coast 设置」里退出桌面。 |
| 卸载 | 从 Windows 设置的「已安装的应用」卸载。个人偏好和导入的素材会保留。 |

需正常运行的资源管理器、Direct3D 11 及 Windows 媒体组件。建议先退出其他接管任务栏或动态壁纸的工具。应用运行时可隐藏 Windows 顶部拖窗布局条，退出时恢复。左右贴靠、最大化按钮和 Win + Z 可继续使用。

## 更新和反馈

本仓库是公开发布渠道。请从本仓库的 Releases 获取安装包。提交反馈时请附版本、Windows 版本、显示器缩放比例和复现步骤。请遮挡账号、网络名称、私人文件及其他个人信息。

Dock 和顶栏基于 [Muelle](https://github.com/crafter-station/Muelle) 修改，感谢原作者和贡献者。详见 [MIT 许可](LumenDock.LICENSE)。雪峰映湖使用 [Lake McDonald Sunrise Panorama](https://commons.wikimedia.org/wiki/File:Lake_McDonald_Sunrise_Panorama_4_12_16_(26351937072).jpg)，NPS / Jacob W. Frank，2016。其余组件和素材的归属见安装目录中的 Notices.txt。

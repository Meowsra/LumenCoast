# Lumen Coast

面向 Windows 11 x64 的桌面工具。把常用的应用放到底部 Dock，网络、声音、电池和系统托盘放到顶栏，桌面文件继续交给资源管理器管理。

[下载最新版本](https://github.com/Meowsra/LumenCoast/releases/latest) · [更新记录](https://github.com/Meowsra/LumenCoast/releases) · [反馈问题](https://github.com/Meowsra/LumenCoast/issues)

## 开始使用

1. 从 Release 的 Assets 下载 x64 MSI。需要离线转发时，可选择带中文说明和校验值的 ZIP。
2. 双击 MSI，确认安装到当前账户。登录启动默认开启，可在安装时取消勾选。登录任务只针对当前账户，无额外延时，无需等电脑空闲或连上网络。系统不允许创建登录任务时使用普通启动项。
3. 点「启动桌面」。在顶栏左侧的系统菜单选择「桌面与壁纸」或「Dock 设置」。

软件处于测试阶段，安装包暂未使用 Windows 代码签名证书。请保留 Windows 安全检查。如果系统或组织策略阻止安装，请停止安装并反馈。GitHub 自动生成的 Source code 压缩包只包含这个发布仓库的文档。

## 常用操作

| 功能 | 使用方式 |
|---|---|
| 启动台 | 单按 Win 或点 Dock 的开始图标。首页显示固定应用，读取可识别的 Windows 开始菜单固定项。右键在本机调整。切到「全部应用」按字母或拼音首字母查找。Win + S 保留 Windows 搜索。 |
| 控制中心 | 点顶栏控制中心看总览，也可以直接点 Wi-Fi、蓝牙、声音、电池或日期。面板在当前显示器顶栏下方打开。新网络密码和蓝牙配对交给 Windows。 |
| 桌面 | 在「桌面与壁纸」选择山水极光、流光海岬或雪峰映湖，也可导入本地图片和视频。|
| 声波 | 动效在本机分析播放设备输出，不使用麦克风，不录制或上传音频。 |
| 回到 Windows | 在开始菜单搜索「退出 Lumen Coast」，或在「Lumen Coast 设置」里退出桌面。 |
| 卸载 | 从 Windows 设置的「已安装的应用」卸载。个人偏好和导入的素材会保留。 |

需正常运行的资源管理器、Direct3D 11 及 Windows 媒体组件。建议先退出其他接管任务栏或动态壁纸的工具。应用运行时可隐藏 Windows 顶部拖窗布局条，退出时恢复。左右贴靠、最大化按钮和 Win + Z 可继续使用。

## 更新和反馈

9.0.0 起可以通过「桌面与壁纸 → 检查更新」获取 GitHub 正式版。默认每天检查一次，可关闭。只有你确认后才会下载安装。程序验证发布清单签名和安装文件的 SHA-256。首次下载时可用 Release 中的 SHA256.txt 核对文件。

如需反馈，请附版本、Windows 版本、显示器缩放比例和复现步骤。登录慢时可查看「Lumen Coast 设置 → 复制诊断信息」中的启动耗时。请遮挡账号、网络名称、私人文件及其他个人信息。

Dock 和顶栏基于 [Muelle](https://github.com/crafter-station/Muelle) 修改，感谢原作者和贡献者。详见 [MIT 许可](LumenDock.LICENSE)。雪峰映湖使用 [Lake McDonald Sunrise Panorama](https://commons.wikimedia.org/wiki/File:Lake_McDonald_Sunrise_Panorama_4_12_16_(26351937072).jpg)，NPS / Jacob W. Frank，2016。其余组件和素材的归属见安装目录中的 Notices.txt。

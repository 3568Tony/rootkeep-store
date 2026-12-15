## 最新版本

| 端 | 版本 | 文件 |
|---|---|---|
| 车机端 | 3.17.8 | RootKeep-Car-3.17.8.apk |
| 随身端（手机） | 3.0.4 | RootKeep-Mobile-3.0.4.apk |
| 电脑端 | 2.6.6 | RootKeep-PC-v2.6.6.exe |

本轮车机端：部分功能免 root 化——状态快照改走文件 + Settings API 采集/回滚（快照落在本应用外部目录 RootKeep/snapshot/，端口/SELinux 仅记录不回滚）；应用管理 APK 扫描/删除走普通通道，受限文件回退 root，系统安装器会话安装免 root；壁纸、日志导出沿用系统 API。Root 专属功能（模块/进程/SELinux/OTA/注入/授权/静默安装/系统目录管理）保持不变。

# rootkeep-store
RootKeep 车机应用商城资源托管：20 款开源车机 APK + 图标 + index.json

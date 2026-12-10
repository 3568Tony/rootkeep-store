# RootKeep 全能模块 v2.2.0

### 一、证书命令行化（`rkx cert`）

原来只有 `rkx cert` 一个命令看结果，想加第二张证书得手工推文件、改权限、改 SELinux 标签。2.2.0 起四件事一行搞定：

```sh
rkx cert                     列出模块里的证书（空目录也能看，会告诉你目录在哪）
rkx cert add /sdcard/a.0     加一张（自动 chmod 644 / chown 0:0 / chcon system_file）
rkx cert rm 07bd765d.0       移除一张
rkx cert export              全部导到 /sdcard/Download/rkx-cert
rkx cert apply               重设权限与标签，并回读 /system 确认
```

**文件名为什么不能随手起**：Android 按 `subject_hash_old`（subject DER 的 MD5 前 4 字节小端十六进制 + `.0`，例如 `07bd765d.0`）找证书，名字不对文件会被直接忽略。车机上算不出来（busybox／toybox 的 `md5sum` 只能算字节流，解析 X.509 subject 要 openssl，本模块不带），所以 `add` 只做校验不猜名字——名字不合规或文件里没有 PEM 头，会直接拒绝并告诉你怎么办：

```sh
# 电脑上（交付目录 证书工具 里）
python 证书工具.py hash 你的证书.crt      # 输出 8 位名字，改好后推给车机
adb push 你的证书.crt /sdcard/Download/a.0
su -c 'sh /data/adb/modules/rootkeep_all/bin/rkx cert add /sdcard/Download/a.0'
```

加进去的证书会同时在 `/data/adb/rootkeep-all-certs/` 留一份源文件，模块升级覆盖 `system/` 时不会丢。

### 二、模块在线更新

`module.prop` 里加了 `updateJson`，指向 `store/module/update.json`。装了本模块的车机，在 Magisk 里点模块的「更新」就能看到新版本号、更新日志和下载地址，不用再连电脑推包。

注意：走的是 GitHub（`raw.githubusercontent.com` 读 JSON、`github.com/.../releases` 下 zip）。车机若连不上 GitHub，这条通道就看不到更新，**不影响任何其它功能**，照旧用 PC 端一键推送或手动装。

（zip RootKeep-AllInOne-2.2.0.zip，3345466 字节，sha256 3654a8e204d24c19e36e3f717cf3448debbbf38841f8108ccf9a266f6163d4c2）

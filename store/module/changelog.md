# RootKeep 全能模块 更新日志

## v2.2.1（2026-12-14，versionCode 221）

适配车机主包 3.17.2 / 39112。持久层脚本回灌改造版，判定与安装链路统一到同一口径：

- `probe.sh`（5482 B）：三端唯一判定口径，两个结论分开给——`RK_CAP=1` 表示拿到 uid0（提权成没成），`RK_VISIBLE=1` 表示 Magisk 生态可见（magiskd + db + Manager + policy 齐）；支持 `--json` 单行输出。
- `root-install.sh`（2433 B）：静默安装用户 APK，支持 split 分包目录与 `.apks` 集合；默认带 `-d` 允许降级（车机已装高版本不再被拦），`keep/replace` 两种模式。
- `magisk-align.sh`（5235 B）：修「提权成功但 Magisk 显示无 root」的对齐问题；幂等可反复跑，`--with-shell` 额外授权 adb shell(uid2000)，`--mg-apk` 顺带装 Manager。
- `root.sh`（9500 B）、`activate.sh`（17536 B）：保活与激活链路改造回灌。

模块包 RootKeep-AllInOne-2.2.1.zip，3,352,742 字节，sha256 7330f695912bf19e9b578610dda88c6b0a32c28a5414ee2c3ec6706831952bb3。

## v2.2.0（versionCode 220）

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

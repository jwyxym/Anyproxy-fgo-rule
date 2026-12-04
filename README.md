# Anyproxy-fgo-rule
用于劫持修改fgo战斗请求响应的规则文件，配合Anyproxy使用。

### 主要功能

	在修改战斗响应数据

	己方从者改为999999hp 999999atk

	技能全改为10级

	宝具等级全为5级

	敌方1hp

	敌方从者动作次数改为1

	敌方从者充能需6格



### 食用方法

##### 	安装*nodejs* 和 *anyproxy*

```shell
npm ci
```

##### 	生成根证书

```shell
npm run ca
```

Windows 生成证书后，可双击 `ca.crt` 安装到系统。证书通常位于：

```text
%USERPROFILE%\\.anyproxy\\certificates\\ca.crt
```

只需将 `ca.crt` 安装到设备，不要泄露同目录下的 `ca.key`。

##### 	将证书安装为 Android 系统证书

Android 7 及以上，很多应用默认不信任用户证书。若要让更多应用信任 AnyProxy 证书，需要 root 权限，并将证书安装到系统证书目录。推荐使用 Magisk 的 systemless 证书模块；直接修改 `/system` 可能因动态分区或只读系统而失败。

1. 在电脑上计算证书哈希（需要 `openssl`）：

```shell
openssl x509 -inform PEM -subject_hash_old -in "%USERPROFILE%\\.anyproxy\\certificates\\ca.crt" -noout
```

假设输出为 `9a5ba575`，将证书重命名为 `9a5ba575.0`。文件名必须是该哈希加 `.0` 后缀。

2. 将证书推送到手机并复制到系统证书目录：

```shell
adb push 9a5ba575.0 /sdcard/9a5ba575.0
adb shell
su
cp /sdcard/9a5ba575.0 /system/etc/security/cacerts/9a5ba575.0
chmod 644 /system/etc/security/cacerts/9a5ba575.0
chown root:root /system/etc/security/cacerts/9a5ba575.0
reboot
```

如果 `/system` 为只读或无法挂载，请使用 Magisk 证书模块，不要强行修改系统分区。重启后可检查：

```shell
adb shell ls -l /system/etc/security/cacerts/9a5ba575.0
```

##### 	执行脚本

	（默认脚本使用了8888和8889端口，如果被占用，请修改成空闲的端口）

```shell
npm run start:with_script
```

##### 设置 Android 代理

默认 HTTP 代理端口为 `8888`。电脑和 Android 设备需要连接同一局域网，并且 Windows 防火墙需允许 Node.js/AnyProxy 访问专用网络。

先在电脑上执行 `ipconfig`，找到电脑的局域网 IPv4 地址，例如 `192.168.1.100`。不能使用 `127.0.0.1`，因为它指向 Android 设备自身。

通过 ADB 设置全局 HTTP 代理：

```shell
adb shell settings put global http_proxy 192.168.1.100:8888
```

检查代理：

```shell
adb shell settings get global http_proxy
```

也可以在 Android 的当前 Wi-Fi 设置中选择“修改网络 → 高级选项 → 代理 → 手动”，填写电脑局域网 IP 和端口 `8888`。

##### 取消 Android 代理

通过 ADB 取消：

```shell
adb shell settings put global http_proxy :0
```

或者删除代理设置：

```shell
adb shell settings delete global http_proxy
```

确认已取消：

```shell
adb shell settings get global http_proxy
```

输出 `null` 或 `:0` 通常表示代理已取消。若通过 Wi-Fi 手动设置，则将“代理”改为“无”。

### 其他

	**ext **中包含适用于fiddler的rule script，替换对应的function即可

---

Fuxk you CSDN 
1989年6月4日

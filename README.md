# CMCC PZ-L8 — 带 QSDK NSS 硬件卸载的 OpenWrt

在**未修改的 OpenWrt 25.12.5 基线**（内核 6.12.94，aarch64）上为 CMCC PZ-L8（IPQ5018 + QCA8337 + QCN6122）启用高通 NSS 硬件卸载。所有驱动直接取自高通官方的 QSDK 14.0 源码，而不是某个厂商 SDK 分支。

有线和**两个射频**的转发都在 NSS 核内完成，包不进 Linux。

在 Actions 里手动触发构建，成功后发一个 [Release](../../releases)，含四个文件：

| 文件 | 用途 |
|---|---|
| `*-squashfs-sysupgrade.bin` | 升级已经在跑 OpenWrt 的路由器：`sysupgrade -n` |
| `*-uboot-recovery.fit` | `192.168.10.10` 的 U-Boot 网页恢复——那个页面唯一接受的文件 |
| `*-squashfs-factory.ubi` | 从厂商固件强制 `sysupgrade -n -F`（对面用 `ubiformat` 写） |
| `*-initramfs-uImage.itb` | 从内存启动，不碰 flash |

默认 LAN 地址是 **192.168.10.1**，U-Boot 网页恢复页（`192.168.10.10`）也用它。首次启动切换成 AP 后，`lan` 改为从上游 DHCP 获取地址，但 `br-lan` 上仍保留 **192.168.10.1/24** 这个固定的管理地址：上游 DHCP 不可用时，把电脑设成同网段静态地址即可登录。

## AP 模式

首次启动自动把镜像从路由器切换成 AP（`98-pzl8-ap-mode`）：

- 四个网口并入同一个 VLAN/网桥，原来的 WAN 口变成普通 LAN 口；
- `lan` 从上游 DHCP 获取地址；
- 关闭 firewall、dnsmasq、odhcpd；
- 主机名设为 `PZ-L8-AP`，时区设为 `Asia/Shanghai`。

## 构建时自定义 WiFi

构建是手动触发的，需要在运行表单里填写：

- `wifi_ssid`：1-32 字节；
- `wifi_password`：WPA2-PSK，8-63 字符。

两个值在构建前写入 `files/etc/config/wireless`，2.4G 和 5G 共用同一个 SSID 和密码。仓库里的 `PZ-L8` / `changeme` 只是占位值，不会出现在构建产物里。

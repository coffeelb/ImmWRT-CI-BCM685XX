# ImmWRT-CI-BCM685XX

## 支持机型

所有机型均调用共用核心 [`WRT-CORE.yml`](.github/workflows/WRT-CORE.yml)，编译产物自动发布至 Releases：

| Workflow | 配置文件 | 目标设备 | 机型专属包 / 硬件说明 |
|---|---|---|---|
| `TEWA-1108V` | `Config/TEWA-1108V.txt` | 天邑 TEWA-1108V (2.5G) | `tianyi_tewa_1108v`，Broadcom `BCM68560_B1`（双核 ARMv8 B53 @ 1.5 GHz、512MB RAM / 256MB NAND、1×2.5G `YT8821C` + 3×1G EGPHY + `Si32192-FM1` FXS 电话口，无 Wi-Fi / 无 USB），含 `luci-app-bcm6856-fxs` + `bcm6856-fxs-h248` + `bcm6856-fxs-sip` |

> 上游 `target/linux/bcmbca/image/Makefile` 的 `DEVICE_PACKAGES` 会自动并入 `kmod-i2c-core`、`i2c-tools`、`ethtool`；公共配置 `Config/GENERAL.txt` 默认启用 BCM685XX 纯源码套件（`kmod-bcm6856-sys`、`luci-app-bcm685xx-status-temp`、`luci-app-bcm6856-pon`、`luci-app-bcm6856-rnr`、`luci-app-bcm685xx-qos`、`luci-app-bcm685xx-client-stats`、`luci-app-bcm685xx-pon-bridge`）。

---

## 默认信息

| 项目 | 默认值 |
|---|---|
| 管理地址 | `192.168.6.1` |
| 主机名 | `ImmortalWrt` |
| 登录密码 | 无（空密码） |
| 界面主题 / 语言 | `bootstrap` / 简体中文（`zh_Hans`） |
| 时区 | `Asia/Shanghai` |

---

## 致谢

- [`VIKINGYFY/CloseWRT-CI`](https://github.com/VIKINGYFY/CloseWRT-CI) — 本仓库 CI 框架上游
- [`crysister/bcm685xx-immortalwrt`](https://github.com/crysister/bcm685xx-immortalwrt) — Broadcom BCM685XX 纯源码 ImmortalWrt 主树（Linux 6.18）
- [`crysister/bcm685xx-packages`](https://github.com/crysister/bcm685xx-packages) — BCM685XX 全套纯源码 Runner 硬件卸载、10G PON/OMCI、FXS (SIP/H.248)、QoS/DPI、桥接与温度挂件
- [`VIKINGYFY/packages`](https://github.com/VIKINGYFY/packages) — `luci-app-wolultra`

## License

[MIT](./LICENSE)

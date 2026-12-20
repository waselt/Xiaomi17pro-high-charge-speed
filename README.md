# 充电加速 (charged)

事件驱动的 Magisk / KernelSU 充电加速模块，仅适配**已实测节点**的小米 17 Pro 同系列 HyperOS（xm_power / MCA 投票接口 + qcom-battery）。

## 功能

- 解除第三方 PPS 充电器握手限制（`pd_verifed`，插拔后自动重写）
- 解除人为限流（`ichg_limit` 投票接口写高电流上限）
- 解除有线充电温度限制（`wired_thermal_remove`，运行时 sysfs，非 dtbo，天然可回滚）
- 激进温控状态机：全速 → 降流（53℃）→ 熔断停充（58℃），带迟滞与熔断恢复
- 单实例守护进程（flock）+ netlink uevent 事件监听（不轮询）+ 分级休眠

## 实测节点（本设备）

| 节点 | 路径 | 协议 |
|---|---|---|
| 停充 | `xm_power/charger/charge_interface/charge_enable` | 投票 `charged all 0/1` |
| 停充 | `.../input_suspend` | 投票 `charged all 0/1` |
| 电流上限 | `.../ichg_limit` | 投票 `charged all <mA>` |
| PPS 握手 | `qcom-battery/pd_verifed` | 单值 0/1 |
| 温控解除 | `xm_power/charger/charger_thermal/wired_thermal_remove` | 单值 0/1 |
| 温度 | `power_supply/battery/temp` | 0.1℃ |

## 使用

1. 刷入模块后先观察：
   ```sh
   su -c "sh /data/adb/modules/charged/tools/diagnose.sh --dry-run"
   su -c "/data/adb/modules/charged/bin/charged --dry-run"
   ```
2. 服务由 `service.sh` 开机自启；手动启动：`su -c "sh /data/adb/modules/charged/service.sh &"`
3. 配置：编辑 `/data/adb/charged/config/charged.conf`，改完 `kill -HUP $(cat /data/adb/charged/state/charged.pid)` 热重载
4. WebUI：KernelSU 管理器模块页「打开 WebUI」，或 Magisk 侧安装 KsuWebUIStandalone 打开
5. 回滚：WebUI「一键回滚」，或 `diagnose.sh --rollback`，或直接卸载模块

## 卸载回滚

所有 sysfs 写入均为易失值（进程停止/拔插/重启自动回落），`uninstall.sh` 会显式投「允许充电」票并复位温控开关。卸载后即恢复刷入前充电行为。

## 构建（Termux）

```sh
pkg install rust clang binutils
sh build.sh   # 产出 bin/charged，并校验只依赖 bionic
```

## 目录

```
bin/charged          Rust 守护进程
service.sh           启动编排 + supervisor 自愈
customize.sh         安装钩子（仅准备目录）
uninstall.sh         卸载清理 + 回滚
webroot/             WebUI（离线单页 + Shell 动作端点）
tools/diagnose.sh    诊断 / --dry-run / --rollback
src/                 Rust 源码
build.sh             Termux 构建脚本
```

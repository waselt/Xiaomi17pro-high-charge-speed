免责声明

本充电提速模块（以下简称“本模块”）由作者基于个人技术研究或兴趣开发，仅供学习、研究与交流使用。在使用本模块前，请务必仔细阅读本声明全部内容。一旦你下载、安装、使用或以任何方式接触本模块，即视为你已充分理解并同意本声明全部条款。

1. 使用风险自担：本模块按“现状”提供，不附带任何明示或默示的保证，包括但不限于对模块功能、安全性、稳定性、兼容性、准确性或适用于特定用途的保证。你应自行评估本模块对你设备、电池、充电器及相关系统的影响，并自行承担全部使用风险。

2. 责任限制：在适用法律允许的最大范围内，作者不对因使用、安装、配置、修改或无法使用本模块而导致的任何直接、间接、附带、特殊、惩罚性或后果性损害承担责任。该等损害包括但不限于：设备损坏、电池鼓包/过热/容量衰减/寿命缩短、充电器或电源适配器损坏、数据丢失、系统崩溃、人身伤害、财产损失、利润损失或第三方索赔等，无论作者是否已被告知该等损害的可能性。

3. 合规使用义务：你应确保本模块的使用符合你所在国家/地区的法律法规、行业标准、设备制造商保修条款及安全规范。因违规使用、超范围使用或在不具备相应技术条件的环境中使用本模块而产生的任何后果，由你自行承担。

4. 第三方因素：本模块可能涉及与第三方硬件、软件、固件或服务的交互。作者不对任何第三方产品或服务的行为、兼容性、安全性或可用性负责，亦不对因第三方因素导致的任何问题承担责任。

5. 无担保与无支持：作者不承诺提供任何形式的技术支持、更新、维护或故障排除服务。作者有权随时修改、暂停或终止本模块的发布与更新，无需另行通知。

6. 条款独立性：本声明任何条款被认定为无效或不可执行的，不影响其余条款的效力。作者保留对本声明的最终解释权及随时修订的权利，修订后的声明自发布之日起生效。

特别提示：充电提速涉及电力电子与电池安全，存在一定风险。如你不具备相关技术知识或对风险有顾虑，请立即停止使用本模块。

# 充电加速 (charged)

事件驱动的 Magisk / KernelSU 充电加速模块，仅适配**已实测节点**的小米 17 Pro 同系列 HyperOS（xm_power / MCA 投票接口 + qcom-battery）。

by deepseek 酷安@waselt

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

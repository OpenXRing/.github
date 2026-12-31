<p align="center">
  <img src="https://raw.githubusercontent.com/OpenXRing/.github/main/assets/openxring-banner.png" alt="OpenXRing Banner" width="100%" />
</p>

# OpenXRing

> 面向小米玄戒 **XRING O1** 平台（`dijun` 小米 15S Pro / `jinghu` 小米平板 7 Ultra / `violin` 小米平板 7S Pro）的 **硬件中立跨系统协作组织**。

**定位原则**：`OpenXRing` 只收纳跨系统通用的共享底座（硬件真相文档、生态总目录与看板、轻量校验脚本，以及按作者意愿共建的 UEFI / Linux 通用硬件层），**上层 5 条操作系统轨道各自原位自治，绝不强行搬仓**。

---

## 核心共享入口

| 仓库 | 定位 | 给谁用 |
| :--- | :--- | :--- |
| **[`OpenXRing/xring-o1-hub`](https://github.com/OpenXRing/xring-o1-hub)** | 全玄戒 3 机型 x 5 OS 生态总目录、兼容矩阵、4 列异步看板与轻量门禁脚本 | 查仓库归属、看谁在做什么、复用 CI 检查脚本 |
| **[`OpenXRing/xring-o1-docs`](https://github.com/OpenXRing/xring-o1-docs)** | 跨系统实证硬件真相库（防砖红线、内存/GPT、寄存器/FF-A、外设坑点）+ 薄地图式 `AGENTS.md` | 查真机实测结论、直接喂给各家 AI 避免重复踩坑 |

---

## 上层 5 大 OS 自治轨道（外部联动索引）

> **同名仓库消歧**：目前社区中存在两座名为 `UniXNU-dijun` 的独立仓库——[`Lw5959/UniXNU-dijun`](https://github.com/Lw5959/UniXNU-dijun) 面向 **原生 iOS 27**，[`ayyy7128/UniXNU-dijun`](https://github.com/ayyy7128/UniXNU-dijun) 面向 **macOS 27.3**，架构与目标系统完全不同，请按需跳转。

| 操作系统轨道 | 核心仓库（原位自治） | 备注 |
| :--- | :--- | :--- |
| **1. HMOS / OHOS** | [`PaeoniaOS-Devices/xiaomi-xring-o1-bsp`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp) / [`xiaomi-xring-o1-kernel`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-kernel) 及 `Hi-Jiajun` 5 座纯硬件公开仓 | `PaeoniaOS-Devices` 为原旧名 `UniOHOS-Devices` 的现行公开组织 |
| **2. 原生 iOS 27** | [`Lw5959/UniXNU-dijun`](https://github.com/Lw5959/UniXNU-dijun) | `dijun` 单槽原生 iOS 27.0.1 全栈工程（含共享寄存器文档与主机回归门禁） |
| **3. macOS / iPadOS (UniXNU)** | [`liang1228/UniXNU-violin`](https://github.com/liang1228/UniXNU-violin) / [`ayyy7128/UniXNU-dijun`](https://github.com/ayyy7128/UniXNU-dijun) / [`ayyy7128/UniXNU-jinghu`](https://github.com/ayyy7128/UniXNU-jinghu) | 三机型共锁 `liang1228/UniXNU-xring-o1-common` 与 `NativeMaliMetal` |
| **4. Windows on ARM64 & UEFI** | [`ayyy7128/Mu-XringO1`](https://github.com/ayyy7128/Mu-XringO1) / [`ayyy7128/O1-WoA-Drivers`](https://github.com/ayyy7128/O1-WoA-Drivers) | 三机型统一 UEFI 引导底座与实机验证 WoA 驱动栈 |
| **5. Linux / Android / Recovery** | [`ayyy7128/jinghu-linux`](https://github.com/ayyy7128/jinghu-linux) / [`ayyy7128/dijun-linux-7.4`](https://github.com/ayyy7128/dijun-linux-7.4) / [`Lw5959/dijun_orangefox`](https://github.com/Lw5959/dijun_orangefox) / [`dijun_skyward`](https://github.com/Lw5959/dijun_skyward) | Arch Linux 6.18 / Linux 7.4 主线与 Recovery 生态 |

---

## 协作底线（纯异步、零会议、重实证）

1. **零闭源污染**：严禁上传 Apple IPSW / DMG、微软 `.sys`、小米原厂 `.bin/.fw/.ta`、超声波校准文件（`reefs.bin`）或任何个人凭据/密钥；所有源码与文档提交需带 `git commit -s`（DCO）。
2. **证据诚实分级**：所有进展严格区分 `host-verified`（仅编译/离线单测/QEMU 通过）与 `hardware-verified`（同轮真机启动实测通过）。
3. **人审带宽优先**：欢迎用任何 AI 工具辅助开发，但 PR 摘要必须由人类亲写 5 行核心结论，且先过仓库自动化门禁再请维护者审阅。详情见 [`CONTRIBUTING.md`](https://github.com/OpenXRing/.github/blob/main/CONTRIBUTING.md)。

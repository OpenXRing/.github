# 硬件防砖红线与安全披露政策

## 不可触碰的硬件防砖红线

任何提交到 `OpenXRing` 的文档、脚本、UEFI 或驱动代码，默认必须遵守以下跨系统安全边界：

1. **严禁回锁 Bootloader**：任何恢复、刷机或测试脚本均不得包含 `fastboot flashing lock` / `oem lock`。
2. **严禁破坏受保护底层分区与双校验 GPT**：严禁写入、擦除或改写 `xloader*`、`xrse*`、各类 `sec_*` 分区、`uefi_a/b`、`persist`、`nvram`、`nvdata`、`gsort`、`protect_f/s`、BCB 或使用工具盲改双校验 GPT。
3. **严禁直接 MMIO 盲写安全引脚或未核验的固件保留内存**：`pinctrl` 偏移 `>= 0x800` 必须走 `xsp1` FF-A 安全路径；必须避开 HyperOS 2/3/4 固件保留内存区间与安全高段。
4. **严禁暴露或刷写用户隐私与不可逆安全区**：不得向用户态暴露 `/dev/rpmb*` 写密钥能力，不得上传包含个人三码、IMEI、密钥或出厂校准私钥的日志与文件。

## 安全问题与误传敏感文件报告

如果你在 `OpenXRing` 任何仓库中发现可能引发变砖的脚本缺陷，或发现有人误传了闭源二进制/凭据：

- 请优先通过 GitHub 仓库的 **Security -> Advisories -> Report a vulnerability** 私密上报；
- 或立即在核心开发者群通知任意一位 `@OpenXRing/maintainers` 成员下架并清理 Git 历史。

# FinaSU v2.1.1 (33448) + SUSFS v2.4.0 for iQOO Neo8 (PD2301)

适用于 vivo iQOO Neo8（型号 V2301A，代号 PD2301，SM8475）OriginOS 6 / Android 16，系统版本 `PD2301_A_16.3.17.0.W10.V000L1`。

## 版本信息

| 项目 | 版本 |
| --- | --- |
| 内核 | Linux 5.10.246-gki-g8c3d0d7851ff |
| 管理器 | FinaSU v2.1.1（33448，提交 19ab34b1） |
| SUSFS | v2.4.0，内置内核（Release AK3 已集成） |

## 目录结构

- `AnyKernel3/`：AnyKernel3 刷机脚本模板，已适配 iQOO Neo8（`PD2301 / PD2301A / V2301A`）
- `manager-kernel/`：FinaSU 内核端源码
- `susfs/`：SUSFS v2.4.0 内核补丁与源码（GPL-2.0）
- `susfs-lkm/`：可选的独立 SUSFS LKM 模块源码
- `config/`：对应内核配置

## 说明

- 内核基于 vivo 官方 SM8475 Android 16 源码（16.3.17.0）。
- 管理器内核代码来自 FinaSU 提交 `19ab34b1`（v2.1.1），放在 `manager-kernel/`。
- Release 中的 FinaSU 16.3.17.0 AK3 已集成 SUSFS v2.4.0 内核补丁并启用 `CONFIG_KSU_SUSFS`，无需额外刷入 LKM 模块。
- `susfs/` 来自 `simonpunk/susfs4ksu` 的 `gki-android12-5.10` 分支快照。
- `susfs-lkm/` 来自 `inforcqb/susfs4ksu-lkm` 提交 `ee27224`，已移除与代码无关的代理说明文件。
- `config/pd2301_16.3.17.0.config` 是实际编译使用的完整内核配置（已启用 SUSFS）。

## 构建提示

1. 准备 vivo `android_16.0_kernel_SM8475` 源码树。
2. 将 `manager-kernel/` 放入 `drivers/kernelsu`（或建立软链接）。
3. 使用 `config/pd2301_16.3.17.0.config` 作为 `.config`，执行 `olddefconfig`。
4. 使用 Clang 12.0.5 / LLD 12.0.5 构建 `Image`，再把 `Image` 放入 `AnyKernel3/` 打包即可。
5. 内置 SUSFS：应用 `susfs/kernel_patches/50_add_susfs_in_gki-android12-5.10.patch`，复制 `susfs/kernel_patches/fs/susfs.c`、`susfs/kernel_patches/include/linux/susfs.h`、`susfs/kernel_patches/include/linux/susfs_def.h` 到内核树，使用本目录配置构建即可。

## 许可与致谢

- AnyKernel3：osm0sis 及贡献者（GPL-2.0）
- FinaSU：FinaSU 项目（GPL-2.0）
- susfs4ksu-lkm：inforcqb/susfs4ksu-lkm（GPL-2.0）
- 本目录仅包含源码与脚本，不包含编译产物。

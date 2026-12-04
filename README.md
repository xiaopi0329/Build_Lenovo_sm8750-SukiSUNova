# Build_Lenovo_sm8750 · SukiSU Nova 版

> 上游: [qdykernel/Build_Lenovo_sm8750](https://github.com/qdykernel/Build_Lenovo_sm8750) · 本仓库把 root 方案从 **BakaSU** 换成 **SukiSU Nova (builtin)**，并补上上游没有的 **KernelPatch + KPM** 链路。构建链、SUSFS 补丁、AVB 签名流程与上游一致。

## 与上游的差异

| 位置 | 上游 (BakaSU) | 本仓库 (SukiSU Nova) |
|---|---|---|
| KSU 源 | `Baka-SU/BakaSU` main | `SukiSU-Nova/SukiSU-Nova` **builtin** 分支 |
| 版本码 | `rev-list --count origin/main + 30700` | `rev-list --count main + 30000 - 4001`（对齐 Nova `kernel/Makefile`） |
| `CONFIG_KSU_FULL_NAME_FORMAT` | 有 | 删除（Nova 由编译期 `-DKSU_VERSION_FULL` 注入） |
| SUSFS CONFIG | 15 项 | 11 项（去掉 BakaSU 专有 5 项，补 `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER`） |
| KPM | 无 | `CONFIG_KPM=y`（Kconfig 里 `select KALLSYMS/KALLSYMS_ALL`） |
| KernelPatch | 无 | 新增步骤 `🩹 Patch KernelPatch + KPM`：自托管 kptools + 官方 kpimg，双 sha256 校验后把内核入口改指 kpimg，管理器才能加载 `.kpm` |
| preinit | 不涉及 | 编译前增加 `make headers_install` |
| 构建自检 | 无 | 新增步骤：headers_install 生效 / `preinit/blob.o` / `CONFIG_KSU` / SUSFS / KPM+EFI 断言 |
| 产物名 | `..._BakaSU_AOSP_Signed` | `..._SukiSUNova_AOSP_Signed`；勾 `enable_kpatch` 时 `..._SukiSUNova_KPM_AOSP_Signed` |

## 为什么只能接 builtin 分支

Nova 的 `main` 是 LKM 重写版：`kernel/Kconfig` 中 `config KSU` 为 `tristate`，全篇没有 `KSU_SUSFS*` 符号，`kernel/extension/susfs_extension.c` 只是 stub —— 走 main 会让 SUSFS 整条线静默失效。`builtin` 保留 in-tree 结构与完整 `KernelSU - SUSFS` 菜单，与本仓库的 `susfs4oki` 补丁路线一致。

## 开关（workflow_dispatch）

| 输入 | 类型/默认 | 说明 |
|---|---|---|
| `kernel_version` | choice / 6.6.89 | 目标内核版本（6.6.56 / 89 / 102 / 118 / 139） |
| `custom_kernel_suffix` `custom_kernel_time` | string / 空 | 覆盖内核名称与构建时间 |
| `enable_susfs` | bool / true | SUSFS 补丁与 11 项 CONFIG |
| `enable_kpatch` | bool / false | KernelPatch + KPM，自动关闭 EFI 生成非 PE 内核 |
| `disable_efi` | bool / false | 仅关 EFI，用于 KP 引导对照 |
| `disable_kasan` | bool / false | 关 KASAN，排查用（实测单关 KASAN 会让本机内核不可引导，仅作对照） |
| `enable_bbg` `enable_ReKernel` `enable_Adios` `enable_droidspaces` `enable_droidspaces_ntsync` `enable_signed` | 各类 | 与上游同名同义 |

## KPM 为什么必须关 EFI

- KPM 不是「编译开关一开就有」：`kernel/extension/kpm/kpm.c` 借助 `__arm64_sys_truncate` 上的 supercall 与 KernelPatch 握手（ABI v2），前提是 kpimg 已接管内核启动并装好 supercall。
- kptools 把内核镜像开头那条 `b` 指令改指 kpimg（入口接管）。实测：**PE/UEFI 布局（`CONFIG_EFI=y`）下 KP 一律卡开机**（03/04/05/06/15 五个对照件全卡）；关 EFI 得到非 PE 布局（offset0=`nop`、offset4=`b`）后，同一个 kpimg 直接开机且 KPM 可用（16 号件）。
- 所以 `enable_kpatch=true` 会自动追加 `# CONFIG_EFI is not set` / `# CONFIG_EFI_STUB is not set`，KP 步骤再断言 `kernel uefi header: false`，否则直接失败退出。
- 官方 `kptools-linux`（release 0.14.0）只认 offset0 为 `b` 的布局，对非 PE 件报 `kernel primary entry: d503201f` 并失败。本仓库自托管的 `kptools-linux-nop` = fork 源码 + 非 PE 入口回退，构建自检与 KP 步骤都用 sha256 固定它。

## 产物验收顺序

1. `out/.config`：`CONFIG_KSU=y`、`CONFIG_KPM=y`（勾 KPM 时）、`CONFIG_KSU_SUSFS=y` 及 11 项子项在；
2. 编译日志：`-- SukiSU-Nova version: 3xxxx [v3.0.0-xxxxxxxx@builtin]`、`-- SUSFS_VERSION: vX.Y.Z`；
3. KP 步骤日志：`kernel uefi header: false` + `patch done`，且校验出 `imm26` 非 0；
4. `Image` strings 可见 `kernelsu`、`/data/adb/ksu`、`susfs is initialized`；
5. AVB 重签后 `verify_image` 通过；
6. 真机启动后装 **Nova 管理器**（`com.sukisu.nova`），执行 `ksud susfs status`，并在管理器里加载 `.kpm` 验证 KPM。

## 注意

- 管理器必须 Nova 版；BakaSU/官方 KernelSU 的管理器识别不了本内核。
- KPM 只在内核里提供加载器，实际模块由管理器侧安装；未刷 KP 内核时管理器会提示不支持（`-EOPNOTSUPP`）。
- 若编译报 `undeclared susfs_*`，是 susfs 补丁与 Nova builtin 期望版本不匹配，回 `susfs4ksu` 换对应 tag。
- `builtin` 分支最后更新 2026-11-15（v3.0.0），上游主推 LKM；升级 Nova 后需重跑全流程。
- release `common` 里的自托管资产（`2026-05.tar.gz` rootless 源码、`boot.img` 6.6.139 原厂模板、`kpimg`、`kptools-linux`、`kptools-linux-nop`）被 CI 的 sha256 断言锁定，替换前先同步工作流里的校验值。

---

## 上游说明（原文）
# Lenovo SM8750 内核构建项目

**`简体中文`** | [English](README-en.md)<br>

[![GitHub](https://img.shields.io/badge/-GitHub|@qdykernel-181717?logo=github&logoColor=white&style=flat-square)](https://github.com/qdykernel/Build_Lenovo_sm8750)
[![Telegram](https://img.shields.io/badge/Telegram-频道-blue.svg?logo=telegram)](https://t.me/qdykernel)
[![酷安|主页](https://img.shields.io/badge/酷安|主页-3DDC84?style=flat-square&logo=android&logoColor=white)](http://www.coolapk.com/u/1624571)
[![Workflow Status](https://img.shields.io/github/actions/workflow/status/qdykernel/Build_Lenovo_sm8750/build.yml?label=Build&logo=github-actions&style=flat-square)](https://github.com/qdykernel/Build_Lenovo_sm8750/actions)
<br>

---

## 📖 项目简介

本项目提供基于 **GitHub Actions** 的自动化内核编译工作流，支持 **Lenovo** 搭载 **SM8750** 平台的设备。通过高度集成的脚本，实现一键编译包含 **(Re)SukiSU**、**SUSFS**、**ADIOS调度** 等功能的 GKI 内核。

### ✨ 主要特性

- 🚀 **全自动化编译** - 基于 GitHub Actions，无需本地环境
- 🔧 **多种 KSU 支持** - ReSukiSU / SukiSU-Ultra 可选
- ⚡ **性能优化** - 集成ADIOS I/O调度补丁
- 💾 **ccache 缓存** - 智能缓存管理，首次编译使用公共缓存提速 50%，二次编译提速 80%
- 📦 **开箱即用** - 自动生成 AnyKernel3 刷入包

---

## 🎯 快速开始

### 方式一：GitHub Actions 云编译（推荐）

#### 步骤 1. Fork 本仓库

点击仓库右上角的 **Fork** 按钮，将本仓库复制到你自己的 GitHub 账户。

#### 步骤 2. 运行工作流

1. 进入你 Fork 的仓库
2. 点击 **Actions** 标签页
3. 选择对应的工作流（见下方说明）
4. 点击 **Run workflow** 按钮
5. 填写编译参数
6. 等待编译完成（首次构建约12分钟）
7. 在 **Artifacts** 中下载编译产物

### 📋 可用工作流

| 工作流 | 说明 | 适用场景 |
|--------|------|----------|
| [build.yml](.github/workflows/build.yml) | 完整内核编译（含 KSU/SUSFS 等） | 集成KSU获取ROOT |
| [clean-caches.yml](.github/workflows/clean-caches.yml) | 清理 ccache 缓存 | 缓存异常或需要重新编译时 |
| [clear_workflows.yml](.github/workflows/clear_workflows.yml) | 清理工作流运行记录 | 保证Action界面整洁

---

## 🔧 高级功能

### 自定义编译选项

在工作流运行时，您可以配置以下参数：

- **kernel_version**: 选择要编译的内核版本
- **KSU Type**: 选择 KernelSU 类型 (ReSukiSU / SukiSU-Ultra)
- **Enable SUSFS**: 是否启用 SUSFS 支持
- **Custom Flags**: 添加额外的编译标志

#### 使用公共缓存

项目会自动从公共缓存仓库下载预编译缓存，首次编译也能享受加速效果。

#### 清理旧缓存

当构建时间超过 8 分钟时，会自动清理旧的 ccache 缓存，避免占用过多 GitHub 存储空间。也可手动运行 [clean-caches](.github/workflows/clean-caches.yml) 工作流清理全部缓存。

---

## 🐛 故障排除

### 常见问题

#### 1. 编译失败

**可能原因**:
- 网络问题导致依赖下载失败
- 源代码存在冲突
- 内存不足

**解决方案**:
- 检查 Actions 日志中的错误信息
- 尝试重新运行工作流
- 清理缓存后重新编译


### 日志分析

#### 查看编译日志

1. 进入 **Actions** 页面
2. 点击对应的 workflow 运行记录
3. 展开各个步骤查看详细输出
4. 重点关注报错步骤

#### 关键日志标记

```
[INFO]    - 一般信息
[SUCCESS] - 成功完成
[ERROR]   - 错误（需立即处理）
```

---

## 🔗 相关资源

### 相关项目

- [OnePlus/Realme 内核编译](https://github.com/qdykernel/Build_Oneplus_Realme_Actionl)
- [SukiSU-Ultra 项目](https://github.com/SukiSU-Ultra/SukiSU-Ultra)
- [ReSukiSU 项目](https://github.com/ReSukiSU/ReSukiSU)

### 社区支持

- **Telegram 频道**: [@qdykernel](https://t.me/qdykernel)
- **酷安主页**: [@qdykernel](http://www.coolapk.com/u/1624571)
- **GitHub Issues**: [提交问题](https://github.com/qdykernel/Build_Lenovo_sm8750/issues)

---

## 📜 许可证

本项目采用 **GPL-3.0** 许可证。

```
Copyright (C) 2024 qdykernel

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```

---

## 📈 项目统计

[![Star History Chart](https://api.star-history.com/svg?repos=qdykernel/Build_Lenovo_sm8750&type=Date)](https://star-history.com/#qdykernel/Build_Lenovo_sm8750&Date)

---

## 📞 联系方式

如有问题或建议，请通过以下方式联系：

- **Telegram**: [@qdykernel](https://t.me/qdykernel)
- **GitHub Issues**: [新建 Issue](https://github.com/qdykernel/Build_Lenovo_sm8750/issues)
- **酷安**: 私信 [@Q1udaoyu](http://www.coolapk.com/u/1624571)

---

**维护状态**: 停止维护

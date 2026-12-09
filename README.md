# LineageOS 21 Unified Build Scripts

从 LineageOS 21 源码树中构建：
- **Treble / GSI** —— 通用 `arm64` GSI（vanilla 或带 GApps）
- **Device** —— 指定设备的常规 LineageOS 映像文件
- **Personal** —— 在上面两种模式上叠加个人补丁组

脚本面向无人值守构建：参数化，任何一步失败立即中止并输出出错行号，自动保存日志。

---

## 仓库内容

 文件 | 作用
 --- | ---
 `buildbot_unified.sh` | 主入口。同步源码 → 打补丁 → 构建 → 把产物收集到 `~/build-output`
 `apply_patches.sh` | 把 `lineage_patches_unified/<group>` 下的补丁应用到对应仓库
 `sign_target_files.sh` | 用 `~/.android-certs` 对 target-files 包做 release 签名（仅 treble 的 `gN` 目标）
 `make_clobber.sh` | 清空 `out/`，用于构建环境损坏时的恢复
 `local_manifests_treble/` | treble 模式用的 `repo` local manifest（GSI 设备树、TrebleDroid overlay、GApps 等）
 `local_manifests_device/` | **需自行创建**，device 模式用的 local manifest

---

## 快速开始

```bash
mkdir -p lineage-21-build && cd lineage-21-build

# 1. 初始化 LineageOS 21 源码树
repo init -u https://github.com/LineageOS/android.git -b lineage-21.0 --git-lfs --no-clone-bundle

# 2. 克隆构建脚本（注意必须指定本地目录名 lineage_build_unified）
git clone https://github.com/vamah09/lineageos-21_build_unified  lineage_build_unified  -b lineage-21-light

# 3. 克隆补丁仓库（必须放在源码树根目录，且目录名固定为 lineage_patches_unified）
git clone https://github.com/vamah09/lineageos-21_patches_unified lineage_patches_unified -b lineage-21-light

# 4. 构建 arm64 vanilla + GApps 两个 GSI
bash lineage_build_unified/buildbot_unified.sh treble 64VN 64GN -y
```

---

## 用法

```
buildbot_unified.sh <device|treble> <target...> [nosync] [personal] [-y]
```

至少要有一个模式和至少一个目标。

### Treble / GSI

```bash
buildbot_unified.sh treble 64VN -y          # arm64 vanilla GSI
buildbot_unified.sh treble 64GN -y          # arm64 + GApps GSI
buildbot_unified.sh treble 64VN 64GN -y     # 两者都构建（每个目标都会先 make installclean）
```

 目标 | lunch combo | 说明
 --- | --- | ---
 `64VN` | `lineage_gsi_arm64_vN-<release>-userdebug` | vanilla，不含 GApps
 `64GN` | `lineage_gsi_arm64_gN-<release>-userdebug` | 含 GApps（由 `local_manifests_treble/manifest.xml` 里的 `vendor/gapps` 决定）

`<release>` 来自 `source vendor/lineage/vars/aosp_target_release`，脚本会检查该变量非空；为空，直接中止。

GSI 的设备树、TrebleDroid overlay、GApps 等都由 `local_manifests_treble/manifest.xml` 拉取，并且**每次构建前**都会用它覆盖 `.repo/local_manifests/`。

### Device

```bash
buildbot_unified.sh device <codename> [<codename> ...] -y
```

device 模式要求仓库里有 `local_manifests_device/`，里面放好目标设备的 local manifest（`device/<vendor>/<codename>`、`vendor/<vendor>`、kernel 等）。目录不存在、或目录里没有 `.xml`，都会直接报错退出。

⚠️ **device 模式使用 AOSP test-keys，脚本不做 release 签名**（签名流程目前只实现在 GSI 路径上）。需要签名设备包时请走 `target-files-package` + `sign_target_files_apks` + `ota_from_target_files` 流程。

同一次运行构建多个设备会复用同一个 `out/`，脚本会告警；跨设备构建建议分两次运行。

### 选项与环境变量

 参数 / 变量 | 默认 | 说明
 --- | --- | ---
 `nosync` | — | 跳过 `repo sync` 与打补丁，直接用当前源码状态构建（补丁需事先打好）
 `personal` | — | 追加 `patches_platform_personal`、`patches_<mode>_personal` 补丁组，产物名加 `-personal`；**同时关闭签名**
 `-y`, `--yes` | — | 非交互模式，不等待按键确认。**cron / CI 必须加**
 `BUILD_OUT_DIR` | `$HOME/build-output` | 产物与日志目录

```bash
# 源码已经同步并打好补丁，只想重新构建
bash lineage_build_unified/buildbot_unified.sh treble 64VN nosync -y
```

---

## 产物

所有产物收集到 `$BUILD_OUT_DIR`（默认 `~/build-output`），构建结束时以 `ls -lh` 列出：

```
lineage-21.0-<YYYYMMDD>-UNOFFICIAL-<codename>[-personal].zip            # device
lineage-21.0-<YYYYMMDD>-UNOFFICIAL-<gsi_target>[-personal][-signed].img # treble
```

- `<YYYYMMDD>` 取 **UTC** 日期（`date -u +%Y%m%d`），与 zip 内部 metadata 的本地日期可能相差一天。
- `-personal` 表示叠加了个人补丁组；`-signed` 表示该 GSI 已用 `~/.android-certs` 做了 release 签名。
- **同名产物已存在时直接报错中止，不会覆盖**。同一天要重复构建，请先挪走或删掉旧产物。
- 每个产物都会打印 `sha256sum`。
- 日志写入 `build-<YYYYMMDD>-<HHMMSS>.log`（进程输出同时打印到终端）。

---

## 签名

只有 **treble 且目标为 `*gN`、并且没有启用 `personal`** 时才会签名（vanilla GSI 不签名）。

`sign_target_files.sh` 在调用签名工具**之前**会先把需要的密钥全部检查一遍（`releasekey`、`platform`、`shared`、`media`、`networkstack`、`sdk_sandbox`、`bluetooth`、`nfc`、`verity`，以及每个 APEX 对应的 `NAME/` 目录和 `NAME.pem` payload key），缺任何一个都会立刻列出并退出，不会等到签名跑到一半才失败。密钥生成方法见 LineageOS Wiki 的 *Signing builds for release*。

若 `~/.android-certs` 不存在：继续构建时，脚本会打印一行原因后**继续执行任务但不签名**；`personal` 构建与 device 构建一律不签名，且会打印原因。

---

## 补丁组

补丁放在另一个仓库 `lineage_patches_unified/` 里（位于源码树根目录），按组分类：

```
lineage_patches_unified/
├── patches_platform/            # 所有构建共用（必需）
├── patches_treble/              # treble 专用（必需）
├── patches_device/              # device 专用（自行创建）
├── patches_platform_personal/   # personal 覆盖层（可选）
└── patches_treble_personal/     # personal 覆盖层（可选）
```

**必需组缺失脚本会直接中止；只有 `*_personal` 组缺失会告警并跳过。**

---

## 清空构建目录

```bash
bash lineage_build_unified/make_clobber.sh
```

直接删除源码树下的 `out/`（`OUT_DIR` ）。等价于 `make clobber`，但**不需要 `lunch`**：clobber 不依赖任何 lunch combo，用 lunch 反而会在目标名不匹配时让清理行为变得不可预期。

当构建产物异常、`out/` 状态异常、或升级了编译工具链之后使用。

---

## 说明与限制

- **补丁会重置仓库**：`apply_patches.sh` 对涉及的每个仓库执行 `reset --hard` + `clean -fd`，任何未提交改动都会丢失。第一次运行前如果想保留手工修改，请先 `git stash` 或建分支。
- **device 构建不签名**，产物为 test-keys；release 签名目前只覆盖 `*gN` GSI。
- **`personal` 会关闭签名**（与产物名后缀一致）。
- 产物文件名使用 **UTC** 日期；同名产物不覆盖，会报错。
- `treble` 模式的每个目标都会执行 `make installclean`，多目标连续构建明显更慢，但能避免上一目标残留影响下一个。
- `.repo/local_manifests/` 在每次构建前会**全量替换**为 `local_manifests_<mode>/` 的内容；替换前会备份到 `$BUILD_OUT_DIR/local_manifests-backup-<日期>-<时间>/`。
- 这些脚本是个人用途的构建工具，不产出任何官方 LineageOS 构建。

---

## 参考并使用了下列及其他项目

- LineageOS 21 编译环境搭建 / 签名密钥生成：<https://wiki.lineageos.org/>
- GSI 构建脚本与补丁组：AndyCGYan 的
  <https://github.com/AndyCGYan/lineage_build_unified>
  <https://github.com/AndyCGYan/lineage_patches_unified>
- TrebleDroid overlay：`TrebleDroid/vendor_hardware_overlay`
- ……
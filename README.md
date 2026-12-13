# polaris super 分区改造（小米 MIX 2S）

把 **小米 MIX 2S（codename `polaris`，骁龙 845）** 的**静态分区**改造成**动态分区（super）**，
让 LineageOS、Project Infinity X、PixelExperience 等现代 ROM 能刷进来。

**这个仓库只管分区。** 刷完 ROM 之后想要 root，看 → [polaris-sukisu-kernel](https://github.com/sanae-kmt/polaris-sukisu-kernel)

---

> ## ⚠️ AI 生成声明
>
> **本仓库的文档和脚本主要由 AI（DeepSeek Harness 中的模型）编写**，由人手在真机上验证。
>
> - 步骤都在一台真实的 MIX 2S 上跑通过，但**不代表在你的设备上一定成立**
> - AI 可能保留旧版本的实测数据、可能前后矛盾、可能漏掉边界情况
> - **照做之前请自己读一遍命令**，尤其是 `sgdisk`、`dd`、`fastboot flash` 这类写操作
> - 分区表改坏会导致变砖，**动手前务必备份 GPT**
>
> 刷机有风险，责任自负。

---

## 问题：原厂 polaris 没有 super 分区

polaris 出厂是 **Android 9 时代的静态分区**方案：

| 分区 | 原厂大小 | 位置 |
|---|---|---|
| `system` | **832 MiB** | sda18（GPT 里的名字是 `cust`，内核叫它 system） |
| `vendor` | **1 GiB** | sde47（sde 上，ext4） |
| `super` | **不存在** | — |

> 名字有诈：`sgdisk --print` 看到的是 GPT 里的名字，和内核 `by-name` 不是一套。
> sda18 在 GPT 里叫 `cust`、在内核里是 system；sda20 叫 `cache`、在内核里是 vendor 的旧位。
> **改分区表以 sgdisk 打印的数字为准，不要按名字猜。**

而 LineageOS 22.2 / Infinity X 等现代 ROM 的 `updater-script` 会调用：

```
update_dynamic_partitions(package_extract_file("dynamic_partitions_op_list"),
                          package_extract_file("unsparse_super_empty.img"))
```

找不到 `/dev/block/by-name/super` 就报：

```
Could not read partition table.
Failed to flash metadata.
script aborted: assert failed: update_dynamic_partitions(...)
error: 25
```

在 TWRP 里刷任何现代 ROM 都是这个错。**不是 ROM 有问题，是分区结构不兼容。**

---

## 解法：从 userdata 里切一块出来做 super

### 改造前后

```
改造前                              改造后
─────────────────────────────       ─────────────────────────────
sda18  cust      832 MiB            sda18  cust      832 MiB（不变）
sda19  recovery   64 MiB            sda19  recovery   64 MiB（不变）
sda20  cache     256 MiB            sda20  cache     256 MiB（不变）
sda21  userdata  232 GiB    ──────▶ sda21  super      16 GiB   ← 新
                                    sda22  userdata  216 GiB    ← 剩下的
```

`sde` 上的 `vendor`(47) 和 `system`(48) **完全不用动** —— super 建好之后，
ROM 里的逻辑分区会覆盖使用它们的空间。

### 命令

在 TWRP 里执行。`sgdisk` 需要自己 push 一份进去（很多 TWRP 不带）。

```sh
# ── 第 0 步：备份！分区表改坏就靠它救命 ──────────────────
sgdisk --backup=/sdcard/gpt_sda_backup.bin /dev/block/sda
sgdisk --backup=/sdcard/gpt_sde_backup.bin /dev/block/sde
adb pull /sdcard/gpt_sda_backup.bin
adb pull /sdcard/gpt_sde_backup.bin

# ── 第 1 步：确认当前布局（记下输出） ────────────────────
sgdisk --print /dev/block/sda

# ── 第 2 步：删掉 userdata（第 21 号），腾出空间 ──────────
sgdisk --delete=21 /dev/block/sda

# ── 第 3 步：建 16 GiB 的 super ──────────────────────────
sgdisk --new=21:0:+16G --change-name=21:super /dev/block/sda

# ── 第 4 步：剩余空间全给 userdata ───────────────────────
sgdisk --new=22:0:0 --change-name=22:userdata /dev/block/sda

# ── 第 5 步：检查 ────────────────────────────────────────
sgdisk --verify /dev/block/sda      # 应输出 "No problems found"

# ── 第 6 步：必须重启！内核缓存的是旧分区表 ──────────────
reboot recovery
```

### 为什么是 16 GiB

Infinity X 2.6 的 `dynamic_partitions_op_list` 里，组 `qti_dynamic_partitions` 上限是 4.81 GiB，
五个逻辑分区加起来 3.54 GiB。16 GiB 留了充足余量，其它 ROM 也基本够用。
如果以后要刷更大的 ROM，可以改成 `+24G`，剩下的照样给 userdata。

### 建 super 容器

分区改名还不够，super 里得先有 liblp 元数据：

```sh
adb push unsparse_super_empty.img /tmp/
adb shell dd if=/tmp/unsparse_super_empty.img of=/dev/block/by-name/super bs=4096
adb shell sync
```

写完读回头应该是 `67 44 6c 61`（`gDla`，liblp geometry magic 的小端字节序）。

> **注意**：TWRP 的 busybox `dd` **不支持 `conv=fsync` / `conv=notrunc`**，
> 加了直接报 `dd: conv option disabled`。写完单独 `sync`。

---

## 刷 ROM

用 ROM 包里的 `boot.img` 和 `recovery.img` 覆盖。以 Infinity X 为例（文件在包的解压目录里）：

```sh
adb push boot.img /tmp/
adb push recovery.img /tmp/
adb shell dd if=/tmp/boot.img     of=/dev/block/by-name/boot     bs=1048576
adb shell dd if=/tmp/recovery.img of=/dev/block/by-name/recovery bs=1048576
adb shell sync
adb reboot recovery
```

进 recovery 后选 `install update` → `Apply from ADB`，然后：

```sh
cd <ROM 包所在目录>          # 必须在包所在目录执行，否则 adb: failed to stat file
adb sideload Project_Infinity_X_....zip
```

成功标志：`Total xfer: 1.00x` + `Install completed with status 0.`

---

## 卡在 Mi logo 不动？不是 vbmeta 的问题

第一次启动大概率会**一直停在 Mi logo**，adb 和 fastboot 全都看不到设备。

很多人（包括我）第一反应是 AVB / vbmeta 验签没过，然后开始折腾 `fastboot --disable-verification`，
**方向完全错了**。

**真实原因**：刚切出来的 `userdata` 分区里**没有文件系统**，init 挂不上 `/data`，卡死在启动早期。

**解法**：进 recovery → `Factory reset` → `format data`。立刻就能进系统。

---

## 踩过的坑

| 坑 | 现象 | 解法 |
|---|---|---|
| sgdisk 改完立刻用 | `/dev/block/sda21` 还是旧大小 | **必须重启**，内核缓存旧分区表 |
| TWRP dd 不支持 conv | `dd: conv option disabled` | 去掉 `conv=fsync`，单独 `sync` |
| 卡 Mi logo | adb 和 fastboot 都看不到设备 | **正常现象**（内核在 USB 初始化前就挂了），靠「音量下+电源」进 fastboot |
| 误以为能靠名字写分区 | `fastboot flash super xxx` 报 `No such partition` | fastboot 阶段只能按 GPT 里的名字写；改名后要先 `fastboot reboot bootloader` 刷新缓存 |
| TWRP 被抹掉 | `fastboot flash boot` 会覆盖 boot 卷 padding 里的 TWRP | 想要 TWRP 就别刷 boot；或用 `fastboot boot twrp.img` 内存启动 |
| `fastboot boot` 自定义镜像 | `Failed to load/authenticate boot image: 00000050` | polaris 的 bootloader 只认官方签名镜像，TWRP/自定义内核都加载不了 |

### 分区表修复（万一改坏了）

官方线刷包 `images/` 目录下有 `gpt_both0.bin` ~ `gpt_both5.bin`。在 fastboot 里：

```sh
fastboot flash partition:0 gpt_both0.bin
fastboot flash partition:1 gpt_both1.bin
fastboot flash partition:2 gpt_both2.bin
fastboot flash partition:3 gpt_both3.bin
fastboot flash partition:4 gpt_both4.bin
fastboot flash partition:5 gpt_both5.bin
fastboot reboot bootloader      # 必须重启，否则 fastboot 缓存旧表
```

> **只有 `gpt_bothN.bin` 能刷**。`gpt_mainN.bin` / `gpt_emptyN.bin` 会被拒，报 `Error Updating partition Table`。

---

## 通用性

这套流程基于 SDM845 平台的分区约定，理论上同理可用于：

- 小米 8（`dipper`）
- 小米 MIX 3（`perseus`）
- 小米 POCO F1（`beryllium`）
- 小米 8 透明探索版（`ursa`）

**但每个机型的 LUN 编号、分区号都不一样**，必须先 `sgdisk --print` 看清楚再动手。
本仓库只保证 polaris 这一台。

---

## 相关

- [polaris-sukisu-kernel](https://github.com/sanae-kmt/polaris-sukisu-kernel) —— 刷完 ROM 后编带 SukiSU Nova 的内核
- [LineageOS polaris 设备页](https://wiki.lineageos.org/devices/polaris/)
- [English README](README.en.md) —— 本页英文版

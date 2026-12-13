# polaris super manual — Converting the Mi MIX 2S to dynamic partitions

Turn the **Xiaomi Mi MIX 2S** (codename `polaris`, Snapdragon 845) from the stock
**static partition** layout into **dynamic partitions (super)**, so that modern ROMs —
LineageOS, Project Infinity X, PixelExperience — can be flashed at all.

**This repository is about the partition layout only.** For root after flashing the ROM,
see → [polaris-sukisu-kernel](https://github.com/sanae-kmt/polaris-sukisu-kernel)

---

> ## ⚠️ AI-generated content notice
>
> **The documents and scripts in this repository were written mostly by an AI**
> (a model running inside DeepSeek Harness), then verified by hand on a real device.
>
> - Every step was run on one real MIX 2S, but **that does not guarantee it holds on your unit**
> - The AI may have left stale measurements in, may contradict itself, may miss edge cases
> - **Read the commands yourself before running them**, especially the writes: `sgdisk`, `dd`,
>   `fastboot flash`
> - Corrupting the partition table means a brick. **Back up the GPT first, always.**
>
> Flashing carries risk. Use at your own risk.

---

## The problem: stock polaris has no super partition

polaris shipped with the **Android 9 era static partition** scheme:

| Partition | Stock size | Where |
|---|---|---|
| `system` | **832 MiB** | sda18 (named `cust` in the GPT, `system` to the kernel) |
| `vendor` | **1 GiB** | sde47 (on sde, ext4) |
| `super` | **does not exist** | — |

> The names lie. `sgdisk --print` shows the GPT names, which are *not* the same set the
> kernel exposes under `by-name`. sda18 is `cust` in the GPT but `system` to the kernel;
> sda20 is `cache` but holds the old vendor slot.
> **Always work from the numbers sgdisk prints, never guess from the names.**

The `updater-script` of every modern ROM (LineageOS 22.2, Infinity X, …) calls:

```
update_dynamic_partitions(package_extract_file("dynamic_partitions_op_list"),
                          package_extract_file("unsparse_super_empty.img"))
```

With no `/dev/block/by-name/super` it fails with:

```
Could not read partition table.
Failed to flash metadata.
script aborted: assert failed: update_dynamic_partitions(...)
error: 25
```

Every modern ROM fails in TWRP with exactly this. **The ROM is fine; the layout is not.**

---

## The fix: carve a super partition out of userdata

### Before and after

```
BEFORE                              AFTER
─────────────────────────────       ─────────────────────────────
sda18  cust      832 MiB            sda18  cust      832 MiB (unchanged)
sda19  recovery   64 MiB            sda19  recovery   64 MiB (unchanged)
sda20  cache     256 MiB            sda20  cache     256 MiB (unchanged)
sda21  userdata  232 GiB    ──────▶ sda21  super      16 GiB   ← new
                                    sda22  userdata  216 GiB    ← remainder
```

`vendor` (47) and `system` (48) on **sde are left completely alone** — once super exists,
the ROM's logical partitions take over the space they used to occupy.

### Commands

Run these inside TWRP. You need to push a copy of `sgdisk` there (many TWRP builds
do not ship one).

```sh
# ── step 0: BACK UP. This is what saves you when the table goes wrong. ──
sgdisk --backup=/sdcard/gpt_sda_backup.bin /dev/block/sda
sgdisk --backup=/sdcard/gpt_sde_backup.bin /dev/block/sde
adb pull /sdcard/gpt_sda_backup.bin
adb pull /sdcard/gpt_sde_backup.bin

# ── step 1: record the current layout (keep the output) ────────────────
sgdisk --print /dev/block/sda

# ── step 2: delete userdata (partition 21) to free the space ───────────
sgdisk --delete=21 /dev/block/sda

# ── step 3: create a 16 GiB super ──────────────────────────────────────
sgdisk --new=21:0:+16G --change-name=21:super /dev/block/sda

# ── step 4: give the rest to userdata ──────────────────────────────────
sgdisk --new=22:0:0 --change-name=22:userdata /dev/block/sda

# ── step 5: check ──────────────────────────────────────────────────────
sgdisk --verify /dev/block/sda      # should print "No problems found"

# ── step 6: MUST reboot — the kernel caches the old table ──────────────
reboot recovery
```

### Why 16 GiB

In Infinity X 2.6's `dynamic_partitions_op_list` the group `qti_dynamic_partitions` is
capped at 4.81 GiB and the five logical partitions total 3.54 GiB. 16 GiB leaves plenty
of headroom and is enough for other ROMs too. If you later want a bigger ROM, use
`+24G`; the remainder still goes to userdata.

### Creating the super container

Renaming the partition is not enough — super needs liblp metadata inside it first:

```sh
adb push unsparse_super_empty.img /tmp/
adb shell dd if=/tmp/unsparse_super_empty.img of=/dev/block/by-name/super bs=4096
adb shell sync
```

Reading it back should start with `67 44 6c 61` (`gDla`, the liblp geometry magic in
little-endian).

> **Note**: TWRP's busybox `dd` **does not support `conv=fsync` / `conv=notrunc`**.
> Adding either gives `dd: conv option disabled`. Run a separate `sync` afterwards.

---

## Flashing the ROM

Overwrite `boot` and `recovery` with the ones from the ROM package. For Infinity X
(the files are in the extracted package directory):

```sh
adb push boot.img /tmp/
adb push recovery.img /tmp/
adb shell dd if=/tmp/boot.img     of=/dev/block/by-name/boot     bs=1048576
adb shell dd if=/tmp/recovery.img of=/dev/block/by-name/recovery bs=1048576
adb shell sync
adb reboot recovery
```

In recovery choose `install update` → `Apply from ADB`, then:

```sh
cd <directory containing the ROM zip>   # must run from that directory, else adb: failed to stat file
adb sideload Project_Infinity_X_....zip
```

Success looks like `Total xfer: 1.00x` plus `Install completed with status 0.`

---

## Stuck on the Mi logo? It is not vbmeta

The first boot will very likely **sit on the Mi logo forever**, with neither adb nor
fastboot showing the device.

Most people (including me) jump to "AVB / vbmeta verification failed" and start messing
with `fastboot --disable-verification`. **Wrong direction entirely.**

**The real cause**: the `userdata` partition just carved out **has no filesystem**, so
init cannot mount `/data` and hangs during early boot.

**The fix**: boot into recovery → `Factory reset` → `format data`. It boots straight away.

---

## Pitfalls I actually hit

| Pitfall | Symptom | Fix |
|---|---|---|
| Using the table immediately after sgdisk | `/dev/block/sda21` is still the old size | **Reboot**: the kernel cached the old table |
| TWRP dd and conv options | `dd: conv option disabled` | Drop `conv=fsync`, run `sync` separately |
| Stuck on Mi logo | Neither adb nor fastboot sees the device | **Expected** (the kernel dies before USB init). Use **Volume Down + Power** to reach fastboot |
| Assuming you can flash a partition by name | `fastboot flash super xxx` → `No such partition` | In fastboot you can only write the names the GPT currently has; after renaming run `fastboot reboot bootloader` to refresh the cache |
| Losing TWRP | `fastboot flash boot` overwrites the TWRP that lives in the boot volume padding | Do not flash boot if you want to keep TWRP, or use `fastboot boot twrp.img` to run it from RAM |
| `fastboot boot` with a custom image | `Failed to load/authenticate boot image: 00000050` | polaris's bootloader only accepts vendor-signed images; TWRP and custom kernels cannot be loaded |

### Repairing the partition table (if you break it)

The official fastboot package ships `gpt_both0.bin` … `gpt_both5.bin` under `images/`.
In fastboot:

```sh
fastboot flash partition:0 gpt_both0.bin
fastboot flash partition:1 gpt_both1.bin
fastboot flash partition:2 gpt_both2.bin
fastboot flash partition:3 gpt_both3.bin
fastboot flash partition:4 gpt_both4.bin
fastboot flash partition:5 gpt_both5.bin
fastboot reboot bootloader      # required, otherwise fastboot keeps the cached table
```

> **Only `gpt_bothN.bin` works.** `gpt_mainN.bin` / `gpt_emptyN.bin` are rejected with
> `Error Updating partition Table`.

---

## Portability

The procedure rests on SDM845 partition conventions and should in principle work for:

- Mi 8 (`dipper`)
- Mi MIX 3 (`perseus`)
- POCO F1 (`beryllium`)
- Mi 8 Explorer Edition (`ursa`)

**But every device has different LUN numbers and partition indices.** Run
`sgdisk --print` and read the output first. This repository only guarantees polaris.

---

## Related

- [polaris-sukisu-kernel](https://github.com/sanae-kmt/polaris-sukisu-kernel) — build a SukiSU Nova kernel after flashing the ROM
- [LineageOS polaris device page](https://wiki.lineageos.org/devices/polaris/)
- [中文原版](README.md) — Chinese original

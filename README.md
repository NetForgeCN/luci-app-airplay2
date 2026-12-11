# luci-app-airplay2 (shairport-sync)

OpenWrt 25.12.x 上的 AirPlay / AirPlay 2 音频接收器，带 LuCI 界面。已在 **OpenWrt 25.12.6** 上按官方 SDK 适配。

- 上游：<https://github.com/mikebrady/shairport-sync>
- 当前版本：**shairport-sync 5.8.2 + nqptp 1.2.9**（OpenSSL 构建，含 AirPlay 2）
- 支持：**OpenWrt 25.12.x（apk）**。本分支不再兼容 master/snapshot，也不再覆盖 24.10 / 23.05 的 opkg 用法。
- 现成安装包：见本仓库 Releases（由 `openwrt-25.12` 分支构建，产物为 `.apk`）。

## 本仓库提供的包

| 包 | 说明 |
| --- | --- |
| `airplay2` | shairport-sync 5.8.2，装为 `/usr/bin/airplay2`，OpenSSL + AirPlay 2 |
| `nqptp` | AirPlay 2 时间同步伴侣（1.2.9，smi11） |
| `luci-app-airplay2` | LuCI 界面（含中文翻译） |

## 25.12 与 master 的关键差异（改了什么）

| 项 | master | 25.12.6 | 本分支处理 |
| --- | --- | --- | --- |
| 包管理器 | apk | apk（25.12 起 opkg 已被移除） | 只保留 apk 安装说明与 `.apk` 产物 |
| 音频门控 | 真实包 `audio-support` / `video-support` | 仍是 kconfig 符号 `@AUDIO_SUPPORT`（`target/Config.in` + `sound.mk`） | `airplay2/Makefile` 固定为 `@AUDIO_SUPPORT`，去掉所有 master 的自适应探测 |
| ffmpeg | `libffmpeg` 提供 `libffmpeg-full` 别名，`FFMPEG_LIBDRM` 默认 y，经 `libdrm` 依赖 `video-support` | `libffmpeg-full` 仍是真包，没有 `FFMPEG_LIBDRM` → `libdrm` → `video-support` 传播 | 删除 `+video-support` 及相关条件；`+libffmpeg-full` 保持不变 |
| SDK 镜像 | `SNAPSHOT` | `x86_64-25.12.6` | CI matrix 固定到 25.12.6；aarch64_generic 为省 CI 时间已在 matrix 中注释，取消注释即可恢复 |
| 官方 nqptp | 1.2.4（smi10） | **仍是 1.2.4（smi10）**，与 master 相同 | 自带 1.2.9（smi11）必须保留；这不是 master 专属处理 |

最后一行最容易误判：OpenWrt 官方 `packages` 的 `openwrt-25.12` 分支里 `net/nqptp/Makefile` 仍是 1.2.4。shairport-sync 5.x 需要 smi11，用官方那份会“连得上但没声音”。所以必须装本仓库的 nqptp，或先卸载官方那份，避免同名包冲突。

## 安装

### 方式一：作为 feed 编译（推荐）

```sh
cd <openwrt 25.12 源码树>

# feeds.conf 只能追加，不要覆盖（覆盖掉官方 feed 会导致依赖全部解析不到）
[ -f feeds.conf ] || cp feeds.conf.default feeds.conf
grep -q 'src-git airplay2' feeds.conf || \
  echo 'src-git airplay2 https://github.com/NetForgeCN/luci-app-airplay2.git;openwrt-25.12' >> feeds.conf

./scripts/feeds update -a
# 只安装需要的包；不要跑 feeds install -a，那会把官方 nqptp 1.2.4 一起装进来
# 如果你之前装过官方 nqptp，先清掉同名包（未装过则无副作用）
./scripts/feeds uninstall nqptp 2>/dev/null || true
./scripts/feeds install -p airplay2 airplay2 nqptp luci-app-airplay2

make menuconfig
#   Sound                    -> <*> airplay2
#   LuCI -> 3. Applications  -> <*> luci-app-airplay2
make -j$(nproc)
```

产物：`bin/packages/<架构>/airplay2/*.apk`。

### 方式二：直接放进 package/

```sh
cd package/
git clone -b openwrt-25.12 https://github.com/NetForgeCN/luci-app-airplay2.git
cd ..
make menuconfig && make -j$(nproc)
```

`package/` 下的包属于 core 级别，天然优先于所有 feed；若之前 `feeds install` 过官方 nqptp，先 `./scripts/feeds uninstall nqptp` 清掉同名的那份。

### 方式三：CI / SDK

`.github/workflows/build-packages.yml` 直接在 `ghcr.io/openwrt/sdk:<arch>-25.12.6` 容器里构建；当前只启用 `x86_64`，其它架构的 matrix 项已注释以节省编译时间：

- 25.12.6 的 release SDK 已经解包好，脚本仍兼容镜像里残留的 `setup.sh`
- `feeds install` 不会改 `.config`，必须显式写入 `CONFIG_PACKAGE_airplay2=y` 等，否则 `make package/xxx/compile` 会静默跳过却报成功
- 产物是 `.apk`，上传时按目录取，不要写 `*.ipk`
- `.github/workflows/verify.yml` 在 push / PR 上跑 Python、shell、JS 语法与 JSON/YAML 解析；rpcd ACL 只放行精确的 `/proc/asound/cards` 读取和 `bluealsa-aplay -l` 命令行，不给整个可执行文件的裸 `exec`

## 在已装好的设备上安装（apk）

Releases 里 `airplay2` / `nqptp` 的包名带架构后缀（当前 CI 只产出 `x86_64`；旧版本可能还留着 `aarch64_generic` 资产），`luci-*` 与架构无关、保持原名：

```sh
# 电脑上
scp nqptp-1.2.9-r1_x86_64-openwrt-25.12.6.apk \
    airplay2-5.8.2-r1_x86_64-openwrt-25.12.6.apk \
    luci-app-airplay2-1.0.0-r2-openwrt-25.12.6.apk \
    luci-i18n-airplay2-zh-cn-openwrt-25.12.6.apk root@<IP>:/tmp/

# 路由器上
apk update
cd /tmp
apk add --allow-untrusted ./nqptp-1.2.9-r1_x86_64-openwrt-25.12.6.apk \
    ./airplay2-5.8.2-r1_x86_64-openwrt-25.12.6.apk \
    ./luci-app-airplay2-1.0.0-r2-openwrt-25.12.6.apk \
    ./luci-i18n-airplay2-zh-cn-openwrt-25.12.6.apk
```

自己编译的包没有签名，必须加 `--allow-untrusted`。若设备上已装官方 `nqptp` 1.2.4，先 `apk del nqptp`。

### 启动与校验

```sh
nqptp -V                     # 必须显示 smi11
/etc/init.d/nqptp enable && /etc/init.d/nqptp start
/etc/init.d/airplay2 enable && /etc/init.d/airplay2 start
```

- 依赖（libffmpeg-full、libavahi、libsodium 等）会自动从官方源安装，flash 紧张的小内存设备注意容量（约 3-5 MB）
- airplay2 与 nqptp 需成套升级：smi 版本不匹配时 AirPlay 2 连得上但没声音

## 配置要点（LuCI → 服务 → Airplay 2）

| 项 | 建议 |
| --- | --- |
| ALSA 输出设备 | 选具体的 `hw:N`，**不要用「默认」**（它指向 card 0，在有板载声卡的机器上往往不是你要的那块） |
| ALSA 混音器控制名称 | 先看 `amixer -c N scontrols`，能列出来才填 `PCM`/`Speaker`；没有硬件混音器的 DAC（如 UAC1 的 SA9023）**必须留空**，填了会打开失败、整条链路无声 |
| 端口 | AirPlay 2 用 **7000**（AirPlay 1 才是 5000）。改完 `restart`，用 `netstat -lntp \| grep 7000` 确认真的换了 |
| 名称 | 支持 `%v`（版本）、`%h`（主机名），`AirPlay2-%v-%h` 即可 |

LuCI 只暴露了常用项，其余走 UCI 直改，例如 5.6.3 新增的两个：

```sh
# 把服务信息交给 metadata 管道而不是自己广播，供自带 mDNS 应答器的程序发布
uci set airplay2.@airplay2[0].mdns_backend='metadata'   # 需要同时开 metadata_enabled
# 同一台机器跑多个实例时给 D-Bus/MPRIS 总线名加后缀（本包未编 dbus，仅供改包者参考）
uci commit airplay2 && /etc/init.d/airplay2 restart
```

## 排障

顺序永远是：**有声卡 → 能出声 → 能投射**。跳步只会分不清问题在哪一层。

### 1. 没有声卡（`--- no soundcards ---`）

```sh
cat /proc/asound/cards
aplay -l
```

先分清"驱动没装"还是"设备没枚举"：

```sh
find /lib/modules -name 'snd-usb-audio*'
lsmod | grep snd
ls /sys/bus/usb/devices/
```

| 看到什么 | 判断 |
| --- | --- |
| 只有 `usb1`、`usb2`、`2-1`、`2-1:1.0` 这种节点 | 没有外部 USB 设备枚举成功，不是驱动问题 |
| `2-1` 且 `idVendor=8087`、`idProduct=8000` | 这是主板内置的 Intel Rate Matching Hub（dmesg 里有 `hub 2-1:1.0: 8 ports detected`），不是你的音箱；真实设备是 `2-1.2`、`1-1` 这种带点的子节点 |
| 驱动在、设备也在，但还是没有卡 | `modprobe snd-usb-audio`，再看 `dmesg \| tail` |

音箱没枚举时先换口（后置直连主板，别用前置面板/延长线）、换**数据线**——大量"USB 音箱"配的是纯供电线（只有 VBUS/GND），插上永远不枚举。插个 U 盘到同一口可立刻区分是口坏了还是线的问题。若音箱另有 3.5mm 或蓝牙，它的 USB 很可能只供电。

x86 想用机箱后的 3.5mm，还需要 HDA（`kmod-usb-audio` 只管 USB 声卡）：

```
CONFIG_PACKAGE_kmod-snd-hda-intel=y
CONFIG_PACKAGE_kmod-snd-hda-codec-realtek=y
CONFIG_PACKAGE_kmod-snd-hda-codec-hdmi=y
```

### 2. 有声卡但放不出声

```sh
cat /proc/asound/cards                      # 记下编号
amixer -c 0 scontrols                       # 混音器真实名字
amixer -c 0 sset Master 80% unmute
head -c 1000000 /dev/urandom | aplay -D plughw:0 -t raw -f S16_LE -r 48000 -c 2
```

`aplay` 打白噪声不需要任何音频文件（OpenWrt 的 `alsa-utils` 不一定带 `speaker-test`）。能听到"沙沙"声，才说明硬件链路通了，这时再去调 airplay2。

### 3. 手机连上但声音还在手机里 / 电脑点一下灰掉再恢复

这就是 airplay2 最后写 ALSA 失败：设备名不对或打不开。

```sh
cat /proc/asound/cards
uci set airplay2.@airplay2[0].alsa_output_device='hw:0'
uci set airplay2.@airplay2[0].alsa_mixer_control_name=''
uci commit airplay2 && /etc/init.d/airplay2 restart
logread -f | grep -iE 'airplay2|shairport|nqptp|alsa'
```

排完设备仍无声，再依次确认：

- `nqptp -V` 必须是 `smi11`（官方 1.2.4 的 smi10 不行）
- `airplay2 -h | head -6` 不能出现 `IMPORTANT NOTE`（出现即缺 fltp AAC，AirPlay 2 不可用）
- 端口 7000 在 `LISTEN`，且与界面里填的一致
- 隔离定位：`airplay2 -c /var/etc/airplay2-airplay2.conf --service-type=classic -v`，AirPlay 1 有声、AirPlay 2 没声就集中查前两条

### 4. menuconfig 里搜得到、菜单里看不到

25.12 上本包的条件只有 `@AUDIO_SUPPORT`，不要套用 master 的 `FFMPEG_LIBDRM` / `video-support` workaround（25.12 没有 `video-support` 包）：

```sh
# 先看目标是否带音频能力（USB / PCI 会 select AUDIO_SUPPORT）
grep -n 'CONFIG_AUDIO_SUPPORT' .config
# Sound -> kmod-sound-core 也要选上
```

## 上游更新（自动）

`.github/workflows/upstream-check.yml` 每天检查一次 shairport-sync 与 nqptp 的新 tag：

- 有更新 → 改写 `PKG_VERSION` / `PKG_HASH` / `PKG_RELEASE`，同步本文件里所有写着版本号的地方（顶部版本行、安装命令里的产物名、指向上游 tag 的文档链接），推 `chore/<包>-<版本>` 分支并开 PR（base = `openwrt-25.12`），再派发一次 `Build packages` 做编译验证
- 同一版本再检查一次时分支已存在，只刷新 PR 正文、不动分支，人工补的提交不会被覆盖
- 没有更新 → 什么都不做，不产生空提交
- PR 正文会列出两个包的 SMI 版本；不一致时显著提示——这是最容易漏、又必然导致"连得上但没声音"的地方
- 仓库如果没开 "Allow GitHub Actions to create and approve pull requests"，开 PR 会被拒；这种情况下工作流改为开 issue 通知，并在正文里给出手动开 PR 的链接

逻辑在 `scripts/check_upstream.py`，本地也能跑：

```sh
python3 scripts/check_upstream.py --dry-run     # 只看结果，不改文件
python3 scripts/check_upstream.py               # 直接改 Makefile
python3 scripts/check_upstream.py nqptp         # 只查某个包
```

## 构建细节

- plist 代码生成补丁：`airplay2/patches/100-plist-codegen-without-host-tools.patch`，用构建主机的 python3 生成 AirPlay 2 的二进制 plist，不需要 `plistutil` / `xxd`；解析失败直接终止构建
- `PKG_BUILD_DIR` 需手设为 `$(BUILD_DIR)/shairport-sync-$(PKG_VERSION)`（源码包解压目录名与 `PKG_NAME` 不一致）
- nqptp 的 init 为 `START=98`（先于 airplay2 的 99）并带 respawn
- shairport-sync 5.x 无法在 mbed TLS 下构建 `--with-airplay-2`，因此只保留 OpenSSL 单一构建
- 25.12 的 `libffmpeg-full` 仍是真实包，不需要 master 上"用 `libffmpeg` 提供别名"的处理

## 许可

GPL-3.0，见 [LICENSE](LICENSE)。shairport-sync 与 nqptp 按各自上游许可证分发。

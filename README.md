# totk-recomp-flatpak

非官方 **TotK Recomp**（《塞尔达传说：王国之泪》Switch 版静态重编译项目）安装器的 Flatpak 封装。

**构建方式**：直接解包上游官方 Linux AppImage Release 并重新打包为 Flatpak，**不做源码编译**，因此构建快、产物与上游完全一致。

- 上游源码：https://github.com/valentderah/totk-pc-recomp
- 上游制品：`TotK-Setup-0.6.0-x86_64-pgo.AppImage`

---

## 和 Savage Wind 那套的关键区别

上游**没有**直接可分发的游戏可执行文件。Release 里给的是 **setup（安装器）**：
它读你自己的游戏 dump，用包内自带的 LLVM 工具链在**本机**把游戏逐函数翻译并编译成 `totk`，
再准备好着色器缓存。所以本 Flatpak 封装的是这个安装器，而不是一装就能玩的游戏。

| | Savage Wind（旷野之息） | TotK Recomp（王国之泪） |
|---|---|---|
| 上游产物 | 直接可运行的 `savagewind` | `totk-setup` 安装器 |
| 首次启动 | 选目录 → 编译（约 6 分钟） | 选 dump 与安装目录 → 翻译 + 编译 + 着色器准备（约 20-40 分钟） |
| 游戏产物 | `/app/bin/savagewind` | 你选的安装目录里的 `totk`（在沙箱外） |
| AppImage 体积 | 86 MB | 243 MB（解包约 947 MB） |

---

## 下载安装

从本仓库的 [Releases](../../releases) 页面下载 `io.github.jcleng.TotKRecomp.flatpak`：

```bash
flatpak install --user io.github.jcleng.TotKRecomp.flatpak
flatpak run io.github.jcleng.TotKRecomp
```

## ⚠️ 重要：需要自备游戏文件

**本包不含任何版权游戏资源、密钥或 DUMP 工具。** 你需要自己合法获得的《王国之泪》：

- 本体：XCI / NSP / NSZ（1.0.0）
- 更新：1.1.0 / 1.2.1 / 1.4.3 的 NSP / NSZ
- `prod.keys`
- 可选：Switch 固件目录（`Contents/registered`），仅在中文/韩文/繁体需要系统共享字体时使用

安装器窗口里逐项选择，然后指定一个**安装目录**（建议放在家目录下，比如 `~/Games/TotK`），
点开始后它会在该目录里完成全部工作。上游采取零容忍政策，不提供、不分发任何游戏文件。

运行要求：x86-64 CPU（有 AVX2 走默认 v3 构建，只有 SSE4.2 会自动退化为 v2 构建）、
**Vulkan 1.3** 显卡驱动、16 GB 内存、约 40 GB 空闲磁盘（RomFS + 编译中间物 + 着色器缓存）。

## 编译完成之后：两种启动方式

安装器会在你选的目录里生成普通可执行文件 `totk` 与 `libSDL3.so.0`。

### 方式一：直接从宿主机运行（普通发行版，推荐）

```bash
~/Games/TotK/totk
```

这是最干净的做法：游戏就是个普通 Linux 程序，不进任何沙箱。安装器完成页的 *Play* 按钮也是这么做的
（`subprocess.Popen([dest/totk])`）。

### 方式二：在沙箱内运行（NixOS 等宿主无法直接运行它的系统）

NixOS 不提供 `/lib64/ld-linux-x86-64.so.2`，而游戏二进制的 PT_INTERP 写死了这个路径，
直接跑会报 `NixOS cannot run dynamically linked executables`。这时可以用本包提供的
**第二个菜单项 `TotK`**，它在沙箱内启动游戏（借用 runtime 的 glibc）。

先告诉它游戏装在哪（**只需要设置一次**，菜单启动也能生效）：

```bash
flatpak override --user --env=TOTK_GAME_DIR=/home/jcleng/work/mywork/yuzu/gg io.github.jcleng.TotKRecomp
```

然后从应用菜单点 **TotK**，或：

```bash
flatpak run --command=totk-play io.github.jcleng.TotKRecomp
```

`TOTK_GAME_DIR` 指向**含有 `totk` 的那个目录**（不是父目录）。也可以用环境变量临时覆盖：

```bash
flatpak run --env=TOTK_GAME_DIR=/path/to/game --command=totk-play io.github.jcleng.TotKRecomp
```

游戏会在该目录里写 `logs/`、`shader-cache/`、`mesa-cache/`、`profile/`、`build-cache/`，
并读写同目录的 `totk.ini` ——与从宿主机直接运行完全一致（沙箱对家目录有读写权限）。

> 沙箱内运行的注意事项：`totk-play` 把**游戏目录放在 `LD_LIBRARY_PATH` 最前面**，
> 这样游戏自带的 `libSDL3.so.0`（release 编译时用的 4.4.18）会优先于 runtime 的 0.2.30。
> 这一步是必需的：`LD_LIBRARY_PATH` 优先于可执行文件的 `RUNPATH($ORIGIN)`，顺序写反就会用错 SDL。
> CI 里有断言守着这行代码。

## 数据与路径

```bash
# 沙箱内可见的上游 release 树
/app/share/totk-recomp

# 安装器记住的「上次用的游戏文件路径」
~/.var/app/io.github.jcleng.TotKRecomp/data/.local/state/totk-recomp/setup.json
```

游戏安装目录完全由你决定，在家目录里、从沙箱内外都能访问。

## 常见问题

**设置界面里的中文全是问号？**

已修复。**「设置界面」有两种，之前把两者混为一谈了，`c0beaca` 只修了错的那一个：**

| 界面 | 技术栈 | 之前的状态 |
|---|---|---|
| 编译前的**安装器窗口**（选游戏文件、跑编译） | Tk 9 + Xft/fontconfig | `c0beaca` 修的就是这个 |
| 编译后**游戏内的设置菜单**（amiibo、Discord、各项开关） | Dear ImGui（`runtime/ui/`） | **真正一直在报问号的是这个，`c0beaca` 完全没碰到** |

所以如果你的截图是**游戏里按设置键弹出的那个菜单**（左上角一堆标签页、右边一栏说明文字、英文正常而中文是 `?`），
那与 Tk、与 fontconfig 都没有关系。请直接看下面「游戏内设置菜单」一条。

如果你指的是**安装器窗口**：那里的中文靠 Tk/Xft 渲染，上游 `installer/gui.py` 在非 Windows 平台把字体写死成
`DejaVu Sans`（日志框 `DejaVu Sans Mono`，`gui.py:103-104`），而 DejaVu 不含任何汉字。
本包把 Noto Sans CJK 装进 `/app/share/fonts`（`50-flatpak.conf` 里有 `<dir>/app/share/fonts</dir>`，
fontconfig 自动收录），再用 `60-totk-cjk.conf` 让 DejaVu 缺字时优先回退到简体字形。
自查：

```bash
flatpak run --command=sh io.github.jcleng.TotKRecomp -c '
  ls -l /app/share/fonts/noto-cjk/
  fc-list | grep -i "noto sans cjk"
  fc-match "DejaVu Sans:charset=00008bbe"   # 应当输出 Noto Sans CJK SC
'
```

**游戏内设置菜单里中文全是问号？**

已修复（这个才是真正的根因所在）。**问题不在字体缺失，也不在 Tk/fontconfig，而在上游写死的绝对路径**：

- 菜单文字 = 「一份拉丁小字（内嵌的 roboto）+ 从**系统字体**合并进来的 CJK 字形」，
  见 `runtime/ui/menu.cpp` 的 `fonts_up()`：它调 `plat_font_path()` 拿路径，`plat_file_read()` 读文件，
  再把字形合并进图集（`MergeMode = true`）；
- `plat_font_path()`（`runtime/platform/linux.c:1254`）只 `stat` **五个写死的路径**，
  没有任何环境变量、程序参数或配置文件能改：

  ```c
  static const char *files[] = {
      "/usr/share/fonts/noto-cjk/NotoSansCJK-Regular.ttc",
      "/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc",
      "/usr/share/fonts/google-noto-cjk/NotoSansCJK-Regular.ttc",
      "/usr/share/fonts/noto/NotoSansCJK-Regular.ttc",
      "/usr/share/fonts/truetype/noto/NotoSansCJK-Regular.ttc",
  };
  ```

  这是普通 Linux 发行版（和 SteamOS）的布局，恰好是 Flatpak 里唯一不存在的那一种：
  `/usr` 是 runtime 自己的（不带 CJK 字体）、本包只能写 `/app`、宿主字体在 `/run/host/fonts`；
- 五个路径全部落空 → `merged` 为 0 → **一个 CJK 字体都没合并** → 只剩拉丁字形的图集，
  每个汉字画成 `?`。英文（`amiibo`、`Discord Rich Presence`、版本号）由 roboto 正常渲染，
  所以症状就是「英文正常 + 中文一串问号」。

这一点必须要说清楚：**即使宿主装了 CJK 字体，这个 bug 依然存在**。
例如 NixOS 会把 `/run/current-system/sw/share/X11/fonts` 挂进 `/run/host/fonts`，
`fc-list | grep -ci cjk` 能数出 105 条（含 `NotoSansCJK-VF.otf.ttc`），
安装器窗口的中文也完全正常 —— 但游戏菜单仍然全是问号，因为 `plat_font_path()` 不经过 fontconfig，
它只认那五个绝对路径。所以「`fc-match` 能查到字体」不能用来判断这个问题是否修好。

本包的做法：一个几十行的 `LD_PRELOAD` shim（`totk-cjk-path.c`，由 `totk-play` 注入）拦截
`stat`/`stat64`/`__xstat`/`__xstat64`/`open`/`open64`/`fopen`，**只**在那五个字符串逐字匹配时
重定向到本包的 `/app/share/fonts/noto-cjk/NotoSansCJK-Regular.ttc`，其余任何路径原样透传
（游戏数据、日志、shader 缓存、mods 不受影响）。不改上游二进制，也不需要最终用户装任何东西。

自查（`4 of 4` = 已修好；`0 of 4` = 旧包的症状）：

```bash
grep 'menu: font atlas' ~/Games/TotK/logs/totk.log | tail -1
```

```
[host] menu: font atlas at 43.3 px, language names from 0 of 4 system fonts   # 旧包：中文全是 ?
[host] menu: font atlas at 43.3 px, language names from 4 of 4 system fonts   # 现在：中文正常
```

注意**不要**用 `font.measure()`、`fc-match` 或「字体文件存在」来判断 —— 这三者在 bug 存在时全部通过
（见「为什么 CI 不用 fc-list 断言」一节）。

**0.6.0 起字体选择顺序改了**：上游现在是 `TOTK_MENU_FONT` 环境变量 → fontconfig 查询
（`sans-serif:lang=xx:charset=…`）→ 那五个固定路径。fontconfig 这一层在沙箱里会先命中宿主的
`/run/host/fonts/NotoSansCJK-VF.otf.ttc`，但它是可变字体，上游自带的 stb_truetype 解析不了
（日志 `the font parser cannot read it`），于是 `merged` 仍为 0，ImGui 直接断言崩溃
（`BuildLookupTable(): Assertion 'Glyphs.Size > 0' failed`）。所以 `totk-play` 现在导出
`TOTK_MENU_FONT=/app/share/fonts/noto-cjk/NotoSansCJK-Regular.ttc`（已有该变量时不覆盖），
`LD_PRELOAD` shim 仍然保留，给旧版 totk（只认五条固定路径）兜底。

**Wayland 桌面下报 `no display name and no $DISPLAY environment variable`？**

0.3.13 的第一版包有这个问题，已在当前版本修复；如果还遇到，先 `flatpak update` 到最新 Release。

原因值得记一下：安装器窗口用的是 **Tk 9，它没有 Wayland 后端**（`libtcl9tk9.0.so` 里搜不到任何
`wayland` 符号，`tk windowingsystem` 只会返回 `x11`）。所以纯 Wayland 会话下必须走 XWayland。

第一版清单里同时写了 `--socket=x11` 和 `--socket=fallback-x11`。flatpak 文档写得很明确：

> The `fallback-x11` option makes the X11 socket available only if there is no Wayland socket. …
> The `fallback-x11` option takes precedence when both are supported.

也就是说两者共存时，**`fallback-x11` 优先**：Wayland 会话下 X11 socket 直接不给，
沙箱里 `DISPLAY` 就是空的，`tk.Tk()` 直接抛异常。修法是 `x11` 与 `wayland` 都**无条件**给出，
包装脚本再加一层兜底：`DISPLAY` 为空时自己扫描 `/tmp/.X11-unix/X*` 取实际显示号
（XWayland 的显示号不一定是 `:0`）。CI 里有一条断言直接拉 `flatpak info --show-metadata`，
禁止 `fallback-x11` 回来。

自查：

```bash
flatpak run --command=sh io.github.jcleng.TotKRecomp -c 'echo "DISPLAY=${DISPLAY:-EMPTY}"; ls /tmp/.X11-unix'
```

若 `DISPLAY` 仍为空且 `/tmp/.X11-unix` 里没有任何 socket，说明桌面的 XWayland 没开，手动指定显示号：

```bash
flatpak run --env=DISPLAY=:1 io.github.jcleng.TotKRecomp
```

**【注意】** 这个问题**不影响编译出来的游戏**：`totk` 是 SDL3 程序，原生支持 Wayland 与 X11。

**安装器窗口是英文，能改中文吗？**
能。安装器界面支持 `en`、`ru`、`pt-BR`、`zh-Hans` 四种语言，默认跟随系统 locale（Flatpak 里是 `C.UTF-8`，所以会落到英文）。
包装脚本会把参数透传给安装器，直接指定即可：

```bash
flatpak run io.github.jcleng.TotKRecomp --lang zh-Hans
```

（安装完成后，游戏自身的文本语言在安装器的 *Language* 一栏选择，与界面语言无关。）

**编译到一半没空间 / 想换目录？**
直接重新运行安装器，选一个新目录即可。安装器的每一步都有指纹记录（`totk-install.json`），
同一目录重跑会从中断处继续，也能识别「同一版本的新 release」并只重建受影响的部分。

**安装器说 "release incomplete"？**
说明包体不完整，通常装的是旧版。升级到最新 Release；如果仍有问题，把错误里列出的路径附到 issue。

**选中文时提示缺少共享字体？**
中文/韩文/繁体界面文字需要 Switch 固件里的系统字体（BFTTF）。在上游的 `--firmware` 一栏
指定固件目录（`Contents/registered`）和 `prod.keys` 后，安装器会在安装目录的 `shared-fonts/` 里生成。

如果游戏已经编译完了（不想为了字体重跑一遍十几分钟的编译），单独提取字体就行。
字体必须落在 **`<游戏目录>/shared-fonts/`**（和安装器的产物位置一致）：

```bash
# 用安装器自带的 Python，不要用系统的 python3（下面解释）
flatpak run --command=totk-extract-fonts io.github.jcleng.TotKRecomp \
  --keys /path/to/prod.keys \
  --firmware /path/to/firmware \
  --output /path/to/game/shared-fonts
```

用游戏卡带镜像（xci）也行，把 `--firmware` 换成 `--xci /path/to/game.xci`。
注意 `--output` 指向的目录**必须不存在**（脚本自己会建）。

提取成功的标志是 `shared-fonts/` 里有 `0-standard.bfttf` … `5-nintendo-extension.bfttf`
和 `manifest.json` 共 7 个文件，然后游戏里就能选中文了。

> **为什么不能用 `python3` 直接跑那个脚本？**
> 沙箱里的 `/usr/bin/python3` 是 runtime 的，没有 `cryptography`，直接跑会报
> `ModuleNotFoundError: No module named 'cryptography'`。release 自带的 Python 在
> `/app/share/totk-recomp/python/`（`cryptography` 装在那里），`totk-extract-fonts`
> 就是用它跑脚本的入口。

只支持 `--firmware`（解包好的固件 NCA 目录 / 模拟器的 `Contents/registered`）和 `--xci`（卡带镜像）；
**NSP 不行**，NSP 里不带系统字体（字体在那 6 个系统数据 title 的 NCA 里，
如简中在 `0100000000000814`）。

**Flatpak 里编译，和直接在宿主上跑 AppImage 有区别吗？**
有一点：沙箱内的 glibc 来自 `org.freedesktop.Platform` 25.08，而游戏用包内自带的
`llvm/sysroot`（glibc 2.31，Steam Runtime 的那套）编译与链接，所以**产物不依赖沙箱**，
拿出来的 `totk` 在宿主上直接跑没有任何沙箱残留依赖。

**为什么要 `--filesystem=home`？**
游戏文件（XCI/NSP、keys、固件）和编译产物都在用户目录里。用 `home` 而不是 `host`
是为了不暴露系统分区；上游安装器本来也需要在这些位置读写。

---

## 版本对应

| 项目 | 值 |
|---|---|
| 应用 ID | `io.github.jcleng.TotKRecomp` |
| 上游版本 | TotK Recomp **0.6.0** (`0.6.0+934ff4c1`) |
| 运行时 | `org.freedesktop.Platform` 25.08 |
| 构建来源 | 上游官方 `TotK-Setup-0.6.0-x86_64-pgo.AppImage` |
| AppImage SHA256 | `e5bd9b2fe38e05051cd664755bcc1e00b3f16b123a07f8656e1c353dcf47da79` |

升级上游版本需要修改四处：
1. `io.github.jcleng.TotKRecomp.yaml` 里 `sources[].url` 的版本号和 `sha256`
2. `.github/workflows/build.yml` 里的 `TOTK_VERSION`
3. `io.github.jcleng.TotKRecomp.metainfo.xml` 里的 `<release>`
4. 本文件的「版本对应」表与 `release.txt` 的说明表

上游每个 release 资产的 `digest` 字段就是 sha256，可直接取用：

```bash
gh release view v0.6.0 -R valentderah/totk-pc-recomp --json assets \
  -q '.assets[] | select(.name|test("AppImage")) | "\(.name)  \(.digest)"'
```

升级上游版本时还要留意 AppImage 内部的 `AppRun`：我们的 `totk-recomp-wrapper` 复制了它的环境变量
（`PYTHONDONTWRITEBYTECODE`、`TCL_LIBRARY`/`TK_LIBRARY`、以及 0.4.0 新增的 `PYTHONNOUSERSITE`）。
每次升级都比对一遍 `unsquashfs` 出来的 `AppRun`，不要漏掉新增项。

## 构建流程说明

全部构建都在 GitHub Actions（`.github/workflows/build.yml`）完成，本机不需要装 flatpak：

1. **Prefetch upstream AppImage** —— 先用带重试的 `curl` 把上游 AppImage 下载到 workspace 并校验 sha256。
   上游 release 资产所在的 GitHub CDN 会偶发返回 `504`，而 flatpak-builder 的内置下载器遇到这种抖动
   会直接让整个构建失败，所以这一步单独做，最多重试 10 轮（243 MB 文件，超时给到 30 分钟）。
2. **Patch manifest to local source** —— 把清单里的 remote `url`/`sha256` 就地换成 `path: upstream.AppImage`，
   让 flatpak-builder 只吃本地文件。（仓库里的清单始终保持带 url + sha256 的“可复现”形态。）
3. **Build Flatpak** —— `flatpak-builder` 在 `ghcr.io/flathub-infra/flatpak-github-actions:freedesktop-25.08`
   容器里构建并 `build-bundle` 产出 `.flatpak`。
4. **Verify bundle** —— 实际 `flatpak install --bundle` 一遍，确认 bundle 能被识别。
5. **Verify bundled toolchain inside the sandbox** —— 见下。
6. **Verify the setup GUI starts inside the sandbox** —— 见下。
7. **Compute checksum / Generate release notes** → **Upload artifact**（保留 14 天）→ **Release**
   （push 即自动建 Release，产物附 SHA256）。

### 为什么要在 CI 里真的把安装器和 GUI 跑起来

`totk-recomp` 这个包容易「装得上但一运行就报错」，因为安装器一启动就会校对整棵 release 树：
`installer/layout.py` 的 `missing()` 会逐个 `stat` 自带 Python、clang、lld、sysroot、
`bin/totk_xlate`、`bin/ninja`、`bin/hactool`、`runtime/libtotkrt*.a`、`runtime/deps/**`、
`recomp/patches-v*.txt`、`tools/data/expected-v*.json` 等几十个路径，缺一个就报 "release incomplete"。

所以 CI 里做了四层验证（任何一层失败就直接中断发布）：

| 步骤 | 验证什么 |
|---|---|
| 构建期自检 | manifest 里逐项 `test -e`，并 `import numpy, lz4, cryptography, fontTools, cffi` |
| 沙箱内工具链 | 上面那串路径再查一遍，然后调 `layout.find().missing()`，要求返回空 |
| 沙箱内编译 | 用**包内自带** clang + `--sysroot=llvm/sysroot` + `-fuse-ld=lld` 把 `installer/hostcheck.c` 真的编出来，运行并打印 Vulkan 探测结果 |
| 沙箱内 GUI | 装 Xvfb 起 `:99`，跑**真实的包装脚本** `flatpak run <app> --selftest`（不是绕开 wrapper 直接调 python）：它会建出真窗口、把每一种界面语言的每一页都渲染一遍并断言、然后自己退出，退出码 0 才算通过；同时要求输出里不能出现 `SyntaxWarning`。**这只覆盖安装器窗口，不管游戏菜单** |
| 游戏菜单字体 | 把上游 `plat_file_exists` + `plat_file_read` 逐字复刻成一个小程序，在沙箱里直接问它：不带 shim 必须 `merged=0`（重现 bug），带 shim 必须 `merged=4`；另外验证 `/app/...` 真实文件与 `.bak` 相似路径、不存在路径都不被 shim 改写 |
| X11 授权 | 断言 flatpak 元数据里 `sockets=` 含 `x11` **且不含 `fallback-x11`** —— 按 flatpak 文档，`fallback-x11` 让 X11 「只在没有 wayland socket 时可用」且两者共存时优先，Tk 9 没有 Wayland 后端，一旦带上它 Wayland 桌面下就必然启动失败。另在沙箱内确认 `DISPLAY` 非空、`/tmp/.X11-unix` 可见 |
| 游戏入口 | `totk-play` 的 `LD_LIBRARY_PATH` 必须以游戏目录开头（否则游戏自带的 SDL3 会被 runtime 的覆盖）、必须 `cd` 到游戏目录；再用一个假游戏目录实跑一遍验证行为；缺目录/缺 `totk` 必须报错而非静默失败 |
| 字体工具 | 断言沙箱内 `/usr/bin/python3` **不能** `import cryptography`、自带的 Python **能**，并真的用 `totk-extract-fonts` 跑一遍 `--help`；再确认脚本能 import 同级的 `extract_exefs`/`extract_romfs`（路径写错就 ImportError） |

这几层覆盖了 Flatpak 封装最容易踩的坑：只读 `/app` 导致 Python 写不了 `__pycache__`、
Tcl/Tk 数据目录没设对、`libXft.so.2` 在沙箱里找不到、以及 sysroot 里缺链接期依赖。

### 中文显示的实现：两个界面、两个完全不同的原因

先说结论，因为这里曾经搞错过一次：**「设置界面中文变问号」有两个来源，而它们的技术栈、根因、修法完全不同。**
`c0beaca` 只看见了第一个，就以为已经修完；用户实际报的是第二个。

| | 安装器窗口（编译前） | 游戏内设置菜单（编译后） |
|---|---|---|
| 技术栈 | Tk 9 + Xft/fontconfig（`installer/gui.py`） | Dear ImGui（`runtime/ui/menu.cpp`） |
| 字体从哪来 | fontconfig 的回退链 | 上游**自己 `stat` 五个写死的绝对路径** |
| 真正的根因 | DejaVu 无 CJK 字形 + 沙箱无 CJK 字体 | `plat_font_path()` 的五个路径在 Flatpak 里全不存在 |
| 修法 | 装字体到 `/app/share/fonts` + fontconfig 偏好规则 | `LD_PRELOAD` 路径 shim（`totk-cjk-path.c`） |
| 受宿主字体影响 | 有（装了宿主 CJK 字体就能显示） | **没有**（不经过 fontconfig） |

下面分两节说。

#### 一、安装器窗口（Tk 9）

这里的根因是**沙箱里没有可用的 CJK 字体**，而不是编码问题：

| 事实 | 出处 |
|---|---|
| 界面字体在 Linux 上写死为 `DejaVu Sans` / `DejaVu Sans Mono` | `installer/gui.py:103-104` |
| Tk 9 在 Linux 上走 Xft（上游为此专门用 Xft 重建 Tcl/Tk） | `tools/make_release_linux.py` 的 `build_tk_xft`，并用 `nm -D` 断言存在 `Xft` 符号 |
| DejaVu 不含任何 CJK 字形 | 实测 `DejaVuSans.ttf` 的 cmap |
| Freedesktop runtime 不带 CJK 字体，`/usr/share/fonts` 只读，宿主字体在 `/run/host/...` | 与 Savage Wind 项目相同的实测结论 |

做法（`noto-cjk-font` 模块 + `totk-recomp-wrapper`）：

1. **装字体到 `/app/share/fonts`**。flatpak 的 fontconfig 配置里有 `<dir>/app/share/fonts</dir>`，
   所以字体自动被收录，不需要改任何 `fc-*` 配置就能显示中文。
2. **文件名用 `NotoSansCJK-Regular.ttc`**。这不是随便起的：上游 `plat_font_path` 找的就是这个名字
   （但路径不同，所以还要靠下节的 shim）。
3. **压缩体积**。上游 `00_NotoSansCJK.ttc.zip` 里的 `NotoSansCJK.ttc` 有 45 个字面、112 MB。
   `trim-noto-cjk-ttc.py` 只留 5 个 Regular（JP/KR/SC/TC/HK）——它们共享同一张 CFF 字形表，
   按语言只差 `cmap` 指向哪个变体字，合计 **18 MB**。脚本只用 stdlib（SDK 的 python3 不保证有 fontTools），
   并且自检每个保留的字面都能映射到 `设置設定日本語한국어`。粗体不保留，Tk 会从 Regular 合成。
4. **让字形选择确定**。有了字体还不够：`C.UTF-8` 下 fontconfig 没有语言偏好，
   DejaVu 缺字时会落到集合里第一个 `lang=zh-cn` 匹配 —— 实测是 **Noto Sans CJK JP**，
   汉字能显示但字形是日文的（直/骨/次 等与简体不同）。`60-totk-cjk.conf` 用
   `alias binding="same"` + `prefer` 把 `DejaVu Sans` / `DejaVu Sans Mono` / `sans-serif` / `monospace`
   的**回退列表首位**改成 `Noto Sans CJK SC`。
5. **规则怎么生效**。放在 `/app/share/fontconfig/conf.avail/`，由包装脚本写一份只含 include 链的
   临时主配置（仍然 include runtime 的 `/etc/fonts/fonts.conf`，因此原字体目录与 `50-flatpak.conf`
   全部保留），再通过 `FONTCONFIG_FILE` 指过去。没有直接把 `FONTCONFIG_PATH` 指到 `/app` 下，
   那样会把 runtime 的配置整个丢掉。

> 注意：装了宿主字体（例如 NixOS 把 `/run/current-system/sw/share/X11/fonts` 挂进 `/run/host/fonts`，
> 里面有 `NotoSansCJK-VF.otf.ttc`）的机器上，汉字本来就能显示，只是会落到宿主那个可变字体的
> 日文字形；而在这个环境里 `60-totk-cjk.conf` 的 `prefer` 只会把回退目标从 JP 换成 SC，
> **不会把宿主字体排除**。真正影响可读性的是下面那个写死的路径问题。

#### 二、游戏内设置菜单（Dear ImGui）—— 真正的根因所在

游戏自身的菜单（`runtime/ui/`，Dear ImGui）硬编码了字体位置，这是**真正导致用户看到问号**的那一条：

```c
// runtime/platform/linux.c:1254
static const char *files[] = {
    "/usr/share/fonts/noto-cjk/NotoSansCJK-Regular.ttc",  /* 及另外四个发行版路径 */
};
```

`plat_file_exists()` 用 `stat()` 判断，`plat_file_read()` 用 `open()` 读。两者在沙箱里全部落空
（`/usr` 是 runtime 的；本包在 `/app`；宿主在 `/run/host`），于是 `menu.cpp` 的 `fonts_up()` 里
`merged` 为 0，日志里是 `menu: font atlas at 43.3 px, language names from 0 of 4 system fonts`，
界面上每个汉字一个 `?`，而英文（roboto）正常。

不改上游二进制，改用 `totk-cjk-path.c`：一个几十行的 `LD_PRELOAD` shim，拦截
`stat`/`stat64`/`__xstat`/`__xstat64`/`open`/`open64`/`fopen`，**只**在那五个字符串上
逐字对得上时重定向到本包的字体，其余路径原样透传（所以游戏数据、日志、shader 缓存、mods 不受任何影响）。
由 `totk-play` 注入；用包内自带 clang + `--sysroot` 在构建期编译，最终用户什么都不用装。

### 为什么 CI 不能用 `fc-list` / `measure()` 判定这个问题

这是上一版修复漏掉的**方法论错误**，值得写下来：

| 断言方式 | 看起来合理 | 为什么不可靠 |
|---|---|---|
| 「字体文件在 `/app/share/fonts` 里」 | 是 | 跟游戏一点关系都没有：游戏不读这个目录 |
| `fc-list :charset=8bbe` 能查到 | 是 | 同样只证 fontconfig 能看见，游戏不经过 fontconfig |
| `fc-match "DejaVu Sans:charset=8bbe"` 返回 SC | 是 | 同上；且用户机器上有 105 条宿主 CJK 字体时它照样通过 |
| `font.measure('设置') > 0` | 是 | **缺字时 Xft 照样返回回退字形的推进宽度**，实测完全没 CJK 字体时也不为 0 |
| 看 `--selftest` 退出码为 0 | 是 | 安装器的 selftest 和游戏菜单毫无关系 |

唯一可信的判据是**把上游那两个函数逐字复刻出来，直接问它能不能拿到字体**。CI 里就是这么做的
（`Verify the in-game menu can reach a CJK font`）：先用 `plat_file_exists` + `plat_file_read` 的
复刻程序确认**不带 shim 时必须得到 `merged=0`**（否则说明这个测试根本没在测真东西），
再确认**带 shim 时必须得到 `merged=4`**。另外单独验一条：`/app/share/totk-recomp/installer/gui.py`、
`/app/bin/totk-play` 等真实文件以及 `.bak` 相似路径、不存在路径，都不能被 shim 改写 —— 那是它唯一的风险点。

（`Verify CJK glyphs reach the Tk window` 那条仍然保留，但它验的是**安装器窗口**，不要拿它当游戏菜单的保证。）

## 为什么这样做（可行性依据）
封装前对 AppImage（0.3.13 初次封装，0.4.0 与 0.6.0 复核）做了实际拆包分析：

| 检查项 | 结果 | 影响 |
|---|---|---|
| 入口 | `AppRun` → 自带 `python/bin/python3 -m installer.gui` | 包装脚本只需准备环境变量后 `exec` |
| 资源定位 | `installer/layout.py` 相对「`installer/` 的上一级」查找 | release 树必须**原样**放在同一个父目录下 |
| `/app` 硬编码路径 | 无 | 只读 `/app` 不会造成写入失败 |
| 编译工具链 | `llvm/bin/{clang,lld,llvm-ar}`，RUNPATH `$ORIGIN/../lib` | 整棵 `llvm/` 保留即可，无需 patchelf |
| 链接期依赖 | 全部在 `llvm/sysroot` 内：`libc/libm/libdl/libpthread`(2.31)、`libvulkan.so`、`libSDL3.so`、`libopus.a`、`libvpx.a`；`libzstd.a` 在 `runtime/deps/lib` | 编译**不依赖宿主/沙箱的系统库**，产物也不依赖沙箱 |
| VMA / Vulkan 头 | `runtime/deps/include/{vulkan,vma}` 随包 | 不会触发上游「首次运行联网抓 `vk_mem_alloc.h`」的路径 |
| Python | python-build-standalone + numpy/lz4/cryptography/fontTools/cffi | 自足，无需沙箱 Python |
| Tk | `python/lib/libtcl9tk9.0.so` 需要 `libXft.so.2`、`libfontconfig.so.1`、`libfreetype.so.6`、`libX11.so.6`；前者的 `libXft.so.2`/`libXrender.so.1` **随包自带**，靠主程序 RPATH `$ORIGIN/../lib` 命中。**Tk 9 没有 Wayland 后端**，只能走 X11/XWayland | 其余由 freedesktop runtime 提供。清单里 x11 与 wayland 必须都无条件给出（不能只用 `fallback-x11`），否则 Wayland 会话下 `DISPLAY` 为空、Tk 启动失败 |
| glibc 需求 | `clang` 2.34、`totk_xlate` 2.29、`python3.14` 2.17 | Freedesktop 25.08 满足 |
| 配置路径 | 遵循 `XDG_STATE_HOME`（`$XDG_STATE_HOME/totk-recomp/setup.json`） | Flatpak 自动沙箱化到 `~/.var/app/` |
| 游戏文件是否内含 | 否 | 只有工具链、脚本与着色器列表 |
| 网络需求 | 仅 Windows 的 `--dlss`（下载 `nvngx_dlss.dll`） | Linux 构建路径全程离线；`--share=network` 仍开着，便于将来上游加检查更新 |
| 体积 | AppImage 243 MB，解包约 947 MB | 全部是编译必需，不能裁 |
| CJK 字体 | runtime 与沙箱都不自带；`/usr/share/fonts` 只读。宿主字体在 `/run/host/fonts`（部分发行版会挂进来，但游戏不用它） | 必须自带一份到 `/app/share/fonts`：安装器窗口靠 fontconfig 收录它，游戏菜单靠 `totk-cjk-path.c` 重定向到它（见「中文显示的实现」） |

### 为什么构建期要预编译 installer/ 的字节码

上游 `installer/recent.py` 的模块 docstring 里有一个反斜杠路径（`%LOCALAPPDATA%\TotK Recomp\setup.json`），
在非 raw 字符串里就是无效转义。Python 3.12+ 会在**编译该模块时**抛 `SyntaxWarning`。

关键细节：这是**编译期**警告，发生在 warnings 过滤器生效**之前**，所以：

- `PYTHONWARNINGS="ignore:invalid escape sequence"` 在**全新安装（没有 `.pyc`）时完全无效**
- 一旦有 `.pyc` 缓存，就再也不会出现

所以在清单里用 `compileall` 把 `installer/` 在构建期编好，用户启动时就不会再触发编译，
警告自然不会出现（顺带省掉启动开销）。运行时仍保持 `PYTHONDONTWRITEBYTECODE=1`，因为 `/app` 只读。
CI 里有一条断言：`installer/**/*.pyc` 必须存在，且 selftest 输出里不能出现 `SyntaxWarning`。

## 本仓库结构

```
io.github.jcleng.TotKRecomp.yaml          # Flatpak 清单（核心）
totk-recomp-wrapper                       # 安装器启动包装（环境兜底 + 固定 Tcl/Tk 路径 + fontconfig）
totk-play                                 # 游戏启动脚本（沙箱内运行，TOTK_GAME_DIR 指定位置，注入 CJK 路径 shim）
totk-cjk-path.c                           # LD_PRELOAD shim：把游戏菜单那五个写死的字体路径重定向到本包字体
totk-extract-fonts                        # 提取中文/韩文字体的入口（用 release 自带的 Python）
trim-noto-cjk-ttc.py                      # 把上游 112 MB 的 TTC 裁到 5 个 Regular 字体（18 MB）
60-totk-cjk.conf                          # fontconfig 规则：DejaVu 缺字时优先简体字形
io.github.jcleng.TotKRecomp.desktop       # 桌面入口：安装器
io.github.jcleng.TotKRecomp.play.desktop  # 桌面入口：游戏（TotK）
io.github.jcleng.TotKRecomp.metainfo.xml  # AppStream 元数据
icons/io.github.jcleng.TotKRecomp.png     # 图标（256x256，取自上游 totk-setup.png）
.github/workflows/build.yml               # GitHub Actions 构建 + 验证 + 自动 Release
```

## 本地构建（可选）

本仓库设计为**只在 GitHub Actions 上构建**；若确实需要本地验证，需要 `flatpak-builder` + `org.freedesktop.Sdk//25.08`：

```bash
git clone <this repo>
cd totk-recomp-flatpak
flatpak-builder --user --install --force-clean build-dir \
  io.github.jcleng.TotKRecomp.yaml
flatpak run io.github.jcleng.TotKRecomp
```

## 许可

- Flatpak 清单 / 包装脚本：MIT
- TotK Recomp 本体：MIT，见 [上游](https://github.com/valentderah/totk-pc-recomp)
  （内含 LLVM、Python、SDL3、libvpx、Opus、hactool 等第三方组件，各自遵循其许可证；
  完整清单见包内 `/app/share/totk-recomp/THIRD_PARTY_NOTICES.md`）
- 本项目与 Nintendo / valentderah 均无隶属关系

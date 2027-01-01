# Snake3D-WM

把塞班 S60v3（N-Gage，2006）的《Snakes Subsonic / 贪吃蛇 3D》搬到 **Windows Mobile 5.0–6.5** 的软渲染重制版。
原生 C + 自写软渲染 3D，单 exe，只静态导入 `coredll.dll`；触屏 Pocket PC 与带硬键的 Professional 机型都能玩。

![游戏截图](游戏截图.png)

> 非官方、非商业的技术移植实验，与 Nokia、IOMO Studio 无关，**不含任何原版游戏资源**（模型、贴图、关卡数据、`.adp` 音效均未提取，游戏内音频为本项目自行合成）。

---

## 下载

| 文件 | 内容 |
| --- | --- |
| `Snake3DWM_v1.39_full.zip` | 游戏整包：`snake3dwm.exe` + `snake3d.cfg` + `README.txt`（完整使用说明）+ 授权文件 |
| `Snake3DWM_v1.39_patch.zip` | 补丁包：只有 `snake3dwm.exe`，已装过旧版时替换用 |
| `Snake3DWM_v1.39_src.zip` | 源码包：`src/`、`ce/`、`tests/`、`tools/`、构建与打包脚本、验证日志 |

三个包里的 `snake3dwm.exe` 是同一个文件（MD5 `a2648718deb615c5502b08b066c4b85f`，685,056 字节）。

解压运行包里的全部文件到同一个文件夹，运行 `snake3dwm.exe`。主菜单右上角应显示 `v1.39`。

## 特性

- **13 关通关模式**：逐关解锁，记最高分、排行榜、选关进度，过关自动播放动画并进入下一关。
- **自由模式**：画框模式（围地占地上色、踩到对方地盘减速、爆炸重生）、正常模式。
- **联机对战**：局域网 WiFi（UDP 47700 广播 / TCP 47701）或蓝牙 RFCOMM；主机建房、客机加入、中途观战、下一局入座、掉线由电脑接管。
- **幻影争食**：同图争食，自己实色、对手半透明可穿透，随机抽 13 套布局之一，全场共享道具与破坏效果。
- **触屏优先**：轻点出发、左右滑动转 90°（长拖只转一次，抬手再滑可预输入第二个弯）、按住右下加速、右上暂停；二级菜单左上、准备页右上都是「返回」，全程不需要硬键。
- **软渲染 3D**：定点光栅化 + z 桶排序 + 距离雾 + 泛光，地面按格上色的高饱和马赛克，逐关配色。
- **原版机制**：能量、护盾 8 秒、加速槽、发光能量路径（连击加分）、超空间门、地坑、软墙撞碎、外围硬墙、限时与时间奖励、SNAKES 字母关、Pickup Path。
- **多分辨率**：QVGA / WQVGA / HVGA / VGA / WVGA 与 320×320 方屏，横竖屏跟随系统旋转。
- **存档**：`snake3d.sav` 记进度与排行榜；`snake3d.opt` 记音量、玩家名、蛇的颜色等首选项。

## 操作

| 场景 | 触屏 | 硬键 |
| --- | --- | --- |
| 出发 | 轻点屏幕，或直接左右滑动 | 回车 / 空格 |
| 转向 | 左右滑动 | 左右方向键 |
| 加速 | 按住右下方框 | 按住 Ctrl / F1 |
| 暂停 | 右上双竖线 | 回车 / 空格 / 返回键 |
| 菜单 | 直接点条目 | 上下选择 + 回车或 F1 |

## 配置 `snake3d.cfg`

```
touch_mode=0    0 纯滑动，1 只用屏幕左右键，2 两者都可
swipe=13        滑动阈值 8~32，越小越灵敏
step_ms=180     首关每格毫秒，130~320
key_rot=0       只旋转硬键 0/90/180/270，触屏方向始终跟随屏幕
quality=-1      -1 自动，0 精简，1 标准，2 精细（始终按实际分辨率绘制）
radar=0         1 常显雷达、倒计时、食物标记
sound=1 music=1 总声音 / 背景音乐
fps=0           1 显示帧率
```

`[qvga] [wqvga] [hvga] [vga] [wvga] [square]` 分组可分别覆盖同名选项。删除配置文件恢复内置默认值。

## 构建

需要 Linux x86-64、Bash、Python 3、Zig 0.13.0（不需要 cegcc 或 Visual Studio）。

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install ziglang==0.13.0 pyelftools==0.33 pefile==2024.8.26 unicorn==2.1.4
export ZIG="$(python3 -c 'from pathlib import Path; import ziglang; print(Path(ziglang.__file__).parent/"zig")')"
bash build.sh                            # 交叉编译 → out/snake3dwm.exe
bash test.sh                             # 宿主回归 + 联机联调
python3 tests/arm_smoke.py --audio       # Unicorn 里跑 ARM PE，模拟 waveOut
bash pack.sh                             # 打 full / src 两个 zip
```

源码包内 `BUILD.md` 有完整说明，`verification/` 是最近一次跑通的日志。

## 验证范围

- `tests/regression.c`：87 项玩法回归，自动路线通关 13 关。
- `tests/screens.c`：212,321 种宽高组合的控件边界与命中检查，25 个屏幕尺寸离屏绘制 2,650 帧。
- `tests/mptest.c`：161 项，两种玩法、AI、转向队列、暂停、重生、加速、结算、18 种单机组合与 9 种幻影争食组合。
- `tests/nettest.c` + `tests/arm_net.py`：真实回环 TCP/UDP，加入、满房、观战、替补、断线、结算、双端同步。
- `tests/arm_smoke.py`：ARM PE 在指令模拟器里启动、触摸、按键、旋转、音频、竖屏、逐层返回、幻影争食流程。

## 已知限制

- 原版 `.pakc` 容器尚未解出，模型、贴图、关卡几何、21 个 `.adp` 音效与 Groove 音乐都不是原版资源；音频为程序内合成（每关一首 BGM + 16 种音效）。
- **未在真实 WM 手机上验证**：音频驱动兼容、路由器广播、蓝牙收发、具体 ROM 帧率仍需实机核对。
- 未签名，部分 ROM 需允许未签名程序运行。
- 联机仅支持局域网，不提供互联网匹配。

## 授权

代码授权与免责声明见 `LICENSE.md`。点阵字库见运行包内 `FONT-LICENSE.txt`，Zig 工具链见 `ZIG-LICENSE.txt`。

*Snakes*、*Snakes Subsonic*、N-Gage 及相关名称与商标归其权利人所有。本项目未获授权、未获背书，也不分发原版资源。

---

## English

An unofficial, non-commercial, from-scratch software-rendered port of the N-Gage game *Snakes Subsonic* to Windows Mobile 5.0–6.5 (ARMv4T+). Plain C, own 3D rasterizer, single `snake3dwm.exe` importing only `coredll.dll`; `aygshell.dll`, Winsock and `waveOut` are loaded dynamically when available. UI and documentation are Chinese-only.

| File | Contents |
| --- | --- |
| `Snake3DWM_v1.39_full.zip` | Runtime: exe, config, full manual, licenses |
| `Snake3DWM_v1.39_patch.zip` | Exe only, for upgrading an existing install |
| `Snake3DWM_v1.39_src.zip` | Source, CE startup/PE packing, tests, build scripts, verification logs |

Extract everything into one folder and run `snake3dwm.exe`.

**Features** — 13-level campaign with saves and leaderboard; free play (territory painting, classic); LAN/Bluetooth multiplayer with a phantom food-race mode and spectators; touch-first controls (tap to launch, swipe to turn, hold to boost); resolution- and orientation-adaptive rendering from QVGA to WVGA; energy/shield/boost, glowing pickup paths with combos, hyperspace gates, floor gaps, breakable walls, time bonuses, letter-hunt level.

**Build** — Linux x86-64, Zig 0.13.0, Python 3: `pip install ziglang==0.13.0 pyelftools==0.33 pefile==2024.8.26 unicorn==2.1.4`, then `bash build.sh`, `bash test.sh`, `bash pack.sh`.

**Status** — Host regressions, control-geometry sweeps, loopback network tests and ARM instruction-simulation runs pass. **Not** validated on physical Windows Mobile hardware. Original game assets are not included or extracted; all art and audio are independent re-implementations.

**Disclaimer** — Not affiliated with, endorsed by, or licensed from Nokia or IOMO Studio. *Snakes* / *Snakes Subsonic* and related marks belong to their respective owners.

> （注：部分内容由豆包 AI 生成）
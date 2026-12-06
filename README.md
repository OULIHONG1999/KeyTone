# KeyTone 键响匣

> Windows 全局键盘音效 / 弹琴小工具：pynput 低级键盘钩子监听每一次敲击，pygame 混音器即时发声，F12 循环切换「按键音效 / 音符弹琴 / 预制旋律」三种模式。幽灵式设计——无窗口、无控制台、无托盘、无退出快捷键，只能任务管理器结束进程；唯一反馈是启动/切换时弹出的 tkinter 圆角 toast。

## 功能特性

- 全局监听键盘，每个按键可绑定独立 wav 音效；未映射按键回退 `sounds/default.wav`，保证每个键都有声
- 三种模式 `F12` 循环切换：按键音效（默认）→ 音符弹琴 → 预制旋律，切换弹 toast 并写日志
- `F11` 一键三用：音效方案（用户配置 ↔ 内置默认）、音色（电子琴 / 正弦 / 方波）、曲目（内置 6 首）
- **打断式播放**：单通道 + 播放前 `pygame.mixer.stop()`，新音必定替换旧音，快速连按不叠加、不糊音；长按用 `pressed_set` 去重
- `F9` / `F10` 静默调音量（步进 0.05，0~1）并写回配置
- 单实例保护（命名互斥体）+ 自定义 toast（底部居中、圆角、Acrylic 磨砂、淡入/上推/淡出、跟随系统深浅色与强调色）
- 配置持久化到同目录 `config.json`，日志写同目录 `keytone.log`；PyInstaller 打包单文件 exe（`--noconsole`，约 17.7MB）

## 三种模式与按键分发

模式由模块级变量 `MODE` 表示（`MODE_SOUND=0` / `MODE_NOTE=1` / `MODE_MELODY=2`），每次启动固定从按键音效模式开始，不持久化。

| 模式 | `F11` 行为 | 发声规则 |
|---|---|---|
| 按键音效 `MODE_SOUND` | `switch_sound_profile()`：`SOUND_PROFILES` 用户配置 ↔ 内置默认，经 `SoundEngine.reload_map()` 热重载 | 按键查 `sound_map`，未命中播 `default` |
| 音符弹琴 `MODE_NOTE` | `switch_note_wave()`：`WAVE_NAMES` = 电子琴/正弦/方波 | `NoteEngine.play(char)`，按布局换算 MIDI |
| 预制旋律 `MODE_MELODY` | `switch_melody()`：`MelodyEngine.switch_next()` 循环切曲，写回 `melody_index` | 任意键都推进乐谱游标，播下一个音 |

`on_press` 的优先级：`pressed_set` 去重 → `MODE_TOGGLE_KEY`（`f12`，`(MODE+1) % 3`）→ `f11` 按模式分发 → `CONTROL_KEYS`（`f9`/`f10`）→ 按 `MODE` 播放。控制键本身不发声，且同样受长按去重保护。

## 架构 / 模块

```text
KeyTone/
├─ main.py                 # 单文件主程序：钩子、三引擎、toast、配置、单实例
├─ KeyTone.spec            # PyInstaller 打包配置（datas=[('sounds','sounds')]）
├─ start_ghost.vbs         # 双击无窗口启动（优先 .venv\Scripts\pythonw.exe）
├─ generate_sounds.py      # 生成基础测试音效 → sounds/
├─ generate_presets.py     # 生成 36 个电子琴音 → presets/
├─ download_douyin.py      # 无关小工具：yt-dlp 下载抖音视频
├─ sounds/  presets/       # 6 个内置按键音 / 36 个预制琴音（C3~B5）
├─ DOCS.md  release_notes.md
└─ config.json  keytone.log（运行时生成，已 gitignore）
```

`main.py` 自包含全部逻辑，核心类：

- `SoundEngine`：预加载全部音效，持有 `_sounds`（名称→Sound）、`_raw`（名称→`array('h')` 原始采样）、`_cache`（`(名称, 音调)`→变调后 Sound）、`_default="__default__"`；对外 `volume`/`pitch` 属性、`set_volume()`、`set_pitch()`、`play()`、`reload_map()`
- `NoteEngine` / `MelodyEngine`：前者按 MIDI 号懒合成音符（缓存键 `(音色, midi)`，`set_wave()` 切音色），后者维护曲名列表 + 当前曲 + 已去空格的音符序列 + 游标 `_pos`
- toast 层：模块级隐藏 `tk.Tk()` 根窗口，所有 toast 由主线程 `mainloop`/`after` 驱动（避免多线程各建 Tk 触发 Tcl 非线程安全崩溃）

## 全局键盘钩子（pynput）

使用 pynput 的 `keyboard.Listener`（Windows 下为 `WH_KEYBOARD_LL` 低级钩子），`listener.start()` 起守护线程，主线程进入 `_tk_root.mainloop()` 保活：

```python
def on_press(key):
    try:
        char = key.char.lower()   # 字母/数字/符号键
    except AttributeError:
        char = key.name           # 特殊键：'space' 'enter' 'esc' 'f12' ...
    if char in pressed_set:       # 长按重复回调 → 忽略
        return
    pressed_set.add(char)
```

- `on_release` 只做 `pressed_set.remove(char)`，**永不返回 False**，因此没有退出路径；普通权限即可全局监听，但监听不到以管理员身份运行的窗口内的按键（UAC 隔离）
- 归一化规则决定 `sound_map` 的键名：字符键用小写单字符（`a`、`1`、`/`），功能键用 pynput 的 `key.name`（`space`、`enter`、`esc`、`tab`、`caps_lock`…）

## 音频后端与低延迟策略

后端为 pygame.mixer（SDL2），初始化显式指定单声道 16bit，便于变调按"1 采样 = 2 字节"处理：

```python
SAMPLE_RATE = 44100
pygame.mixer.init(frequency=SAMPLE_RATE, size=-16, channels=1)
pygame.mixer.set_num_channels(1)      # 单通道，配合打断播放
```

低延迟靠四点，全程不在按键回调里读文件或做重计算：① 启动时 `SoundEngine.__init__` 一次性把全部 wav 读进内存（`Sound` + `get_raw()` 采样）；② 变调结果按 `(名称, 音调)` 缓存，`_pitch` 用 `round(..., 3)` 做键；③ 音符按 `(音色, midi)` 懒合成后缓存，二次按键直接命中；④ 播放统一走 `_play_interrupt()`：`pygame.mixer.stop()` → `snd.play()`。

pygame 的 `Sound.play()` 在通道全忙时不会抢占，所以用单通道 + 显式 `stop()` 实现"新音必换旧音"。合成时还会读 `pygame.mixer.get_init()` 的实际声道数，若 SDL 把 mono 改写成 stereo 则把采样复制成 L/R 对。

**变调**：pygame 不支持变调，`SoundEngine._resample()` 用线性插值重采样近似"变速变调"——`rate > 1` 输出变短、音调升高；`rate < 1` 输出变长、音调降低，末尾越界处保持最后一个采样（衰减包络尾部已近静音）。范围 `PITCH_MIN, PITCH_MAX = 0.5, 2.0`，`ADJUST_STEP = 0.05`。

## 音符映射与音色

`NOTE_SEQUENCE` 是一张从低到高的顺序表，序号即半音偏移，基准 `NOTE_BASE_MIDI = 45`（A2）；`NOTE_ROWS = ["zxcvbnm,./", "asdfghjkl;'", "qwertyuiop[]\\", "`1234567890-="]`（低→高），前面接 `NOTE_SPECIAL_LOW`（esc/tab/shift/ctrl/alt/space/enter 等低音区），后面接 `NOTE_SPECIAL_HIGH`（`f1`~`f11` 最高音区）；不在表内的按键（如 F12）静默。

音符合成 0.4 秒、`exp(-8t)` 衰减、44.1kHz；电子琴音色为 `(sin + 0.5·sin2 + 0.25·sin3) / 1.75`，可切纯正弦与方波；播放音量 `engine.volume * 0.7`，共享全局音量。

## 预制旋律与简谱

`MELODIES_DEFAULT` 内置 6 首（小星星、两只老虎、生日快乐、欢乐颂、粉刷匠、铃儿响叮当），可在 `config.json` 的 `melodies` 里增删。简谱规则：`1`~`7` 为 do~si，`'` 高八度、`.` 低八度、`0` 休止（不发声但推进）、空格仅分组。`MelodyEngine.play()` 播完 `_notes[_pos]` 后 `_pos = (_pos+1) % len(_notes)` 循环。

## 音效包目录结构

```text
sounds/            # 内置默认音效，打包进 exe
├─ a.wav  b.wav    # 440 / 493.88Hz 加泛音的"嘟"
├─ space.wav       # C3 低音短促"噗"；esc.wav 为 A5 高音"滴"
├─ enter.wav       # A3 稍长"咚"（原 README 记为「牛来叫妈妈」前 5 秒）
└─ default.wav     # C5 中性短促"嗒"，未映射键兜底

presets/           # 36 个合成电子琴音，不进 exe
└─ C3.wav … B5.wav # 每八度 12 个半音，# 用 s 表示（Cs4.wav、Fs5.wav）
```

路径解析顺序（`SoundEngine._resolve_sound_path`）：绝对路径直接用 → `APP_DIR` 下相对路径 → `resource_path()`（PyInstaller 的 `_MEIPASS` 内置资源）。因此把 `presets/` 放在 exe 同目录即可通过 `sound_map` 引用。

## 配置项（config.json）

启动时在程序目录自动生成（缺失则写入默认值），`load_config()` 只做顶层字段合并，`save_config()` 用 `indent=2, ensure_ascii=False` 写回：

| 字段 | 类型 / 默认值 | 说明 |
|---|---|---|
| `sound_map` | dict，5 条（`a`/`b`/`space`/`enter`/`esc`） | 按键 → 音效路径；F11 切"内置默认"方案时用代码内 `KEY_SOUND_MAP` |
| `default_sound` | `"sounds/default.wav"` | 未映射按键的兜底音效 |
| `melodies` | dict，6 首 | 曲名 → 简谱 |
| `melody_index` | `0` | 选中曲目索引，F11 切曲自动写回 |
| `volume` / `pitch` | `0.5` / `1.0` | 音量 0~1；音调 0.5~2.0，仅能从配置文件调整 |

`config.json` 与 `keytone.log` 均在 `.gitignore` 中，属本地个人配置。

## 单实例机制

启动即用 `kernel32.CreateMutexW(None, False, "Local\\KeyTone_SingleInstance")` 抢命名互斥体，通过 `ctypes.get_last_error() != 183`（`ERROR_ALREADY_EXISTS`）判断是否首实例；句柄用模块级变量 `_mutex_handle` 持有到进程结束防止被回收。已存在实例时弹 toast「已在运行，请勿重复启动」（`wait=True` 同步驱动窗口 mainloop）后 `sys.exit(0)`。

## 构建与运行

依赖：Python 3.13（`DOCS.md` 标注）、`pynput`、`pygame`（SDL 2.28）；toast 用标准库 `tkinter`，单实例/系统主题读取用 `ctypes` 与 `winreg`，故仅支持 Windows。

```bash
pip install pynput pygame
python generate_sounds.py     # 可选：重新生成 sounds/ 下的音效
python main.py                # 前台调试运行
```

实际使用（无窗口）：源码版双击 `start_ghost.vbs` 或命令行 `pythonw main.py`；打包版双击 `dist/KeyTone.exe`（产物不入库，需自行打包）。`start_ghost.vbs` 先切到脚本所在目录，优先用 `.venv\Scripts\pythonw.exe`，否则退回系统 `pythonw.exe`，再 `ws.Run "... main.py", 0, False`（0 = 隐藏窗口，False = 不等待）。

```bash
python -m PyInstaller KeyTone.spec
# 等价于：python -m PyInstaller --noconsole --onefile --name KeyTone --add-data "sounds;sounds" main.py
```

`KeyTone.spec` 中 `datas=[('sounds','sounds')]`、`console=False`、`upx=True`。打包适配两点：`resource_path()` 用 `sys._MEIPASS` 解析内置资源（源码运行回退到项目目录）；`APP_DIR` 取 `sys.executable` 所在目录，保证日志/配置写在 exe 旁边而非临时解压区。`presets/` 不打包。

## 生成脚本

| 脚本 | 产物 | 可调参数 |
|---|---|---|
| `generate_sounds.py` | `sounds/` 下 6 个 wav（纯标准库 `wave`，无依赖） | 每个音一条：`duration`（0.10~0.22s）、`freqs=[(频率Hz, 振幅权重)]`、`decay`（默认 12，越大越短促）、`volume`（默认 0.5） |
| `generate_presets.py` | `presets/` 下 36 个 wav（C3~B5） | `synth_tone(freq, duration=0.3, decay=8.0)`，音色公式与 `NoteEngine` 一致 |

## 日志与排障

- 日志：`logging.basicConfig` 写入 `APP_DIR/keytone.log`（启动、模式切换、音效加载失败、配置读写失败）；某键无声音多为 `sound_map` 键名与 `sounds/` 文件名不匹配，该键静默跳过不崩溃；结束进程用 `Ctrl+Shift+Esc` → 找 `pythonw.exe` / `KeyTone.exe` → 结束任务（幽灵设计，无退出入口）

## 已知限制 / 待办

- **音调无运行时快捷键**：`handle_control()` 保留了 `pitch_up`/`pitch_down` 分支，但 `CONTROL_KEYS` 只映射了 `f9`/`f10`，实际只能改 `config.json` 的 `pitch` 后重启；原 README 的"音量/音调实时调节"仅对音量成立
- **简谱八度记号未真正生效**：`MelodyEngine` 按单字符切分乐谱（`[c for c in 乐谱 if c != " "]`），`'` 和 `.` 会被当成独立音符交给 `_solfa_to_midi()` 并返回 `None`（静默推进）；该函数里的 `"5'"` 键因入参恒为单字符而永不命中，因此带高八度的曲子（如《生日快乐》）会落在基础八度并多出空拍
- 仓库中无 `requirements.txt` / `LICENSE`，依赖版本未固定；只支持 Windows（`winreg`、`ctypes.WinDLL`、Acrylic 均为 Win32 API）；无 GUI、无托盘、无退出入口，且监听不到管理员权限窗口内的按键（UAC 隔离）
- 后续规划（原 README）：tkinter 图形界面可视化编辑映射；`config.json` 持久化已完成 ✅

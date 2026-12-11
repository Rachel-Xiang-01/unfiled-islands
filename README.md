<p align="center">
  <img src="media/logo.png" width="520" alt="雨向上落：未归档群岛">
</p>

<p align="center">
  <b>单人 · 横屏 · 第一人称点击式环境解谜</b><br>
  <sub>十座悬在雾里的岛，十枚黑方块，一个关于「归还」的短篇。</sub>
</p>

<p align="center">
  <a href="https://github.com/Rachel-Xiang-01/-rain/releases/latest"><img src="https://img.shields.io/badge/下载-macOS%20%7C%20Windows%20%7C%20Android-1f4d6b?style=flat-square" alt="下载"></a>
  <img src="https://img.shields.io/badge/版本-1.0.0--dev-8a6a3f?style=flat-square" alt="版本">
  <img src="https://img.shields.io/badge/引擎-Godot%204.7-478cbf?style=flat-square" alt="引擎">
  <img src="https://img.shields.io/badge/语言-中文-2f6f5e?style=flat-square" alt="语言">
  <img src="https://img.shields.io/badge/时长-2--3%20小时-6b5b7a?style=flat-square" alt="时长">
</p>

<p align="center">
  <img src="media/keyart.png" alt="《雨向上落：未归档群岛》主视觉">
</p>

> 雨落不下去，只好往上走。每收回一枚黑方块，雨就往上升一寸。

---

## 这是一款什么游戏

你是一名档案员。世界正在一点点被「归档」——被整理、被索引、被收进抽屉，然后不再被人看见。你要在十座漂在雾里的港口小岛上走完十间屋子，取回十枚黑方块，最后决定：**把它归档、把它用掉，还是留给下一个看见它的人。**

没有战斗，没有倒计时，没有会失败的关卡。你只需要看、听、把东西放回它该在的地方。

| | |
|---|---|
| **十章 · 十座岛** | 每章一座岛、一件证物、一个「放回原处才算完成」的机关 |
| **约 45 个房间** | 首周目 2–3 小时，横屏第一人称，点击即走 |
| **不会卡死** | 错误操作只说明依据不足，不消耗物件、不制造死锁 |
| **三种终局** | 归档、使用，或留给下一个人——结局取决于你的选择 |

---

## 宣传片

| 片名 | 时长 | 观看 |
|---|---|---|
| 游戏宣传片 | 15 秒 | [▶ media/trailer.mp4](media/trailer.mp4) |
| 横屏宣传短片 | 24 秒 | [▶ media/teaser.mp4](media/teaser.mp4) |

## 场景

<table>
  <tr>
    <td width="50%"><img src="media/scene_anchor_square.jpg" alt="锚地广场"></td>
    <td width="50%"><img src="media/scene_arcade.jpg" alt="镜廊"></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/scene_pipe_channel.jpg" alt="水渠"></td>
    <td width="50%"><img src="media/scene_waiting_room.jpg" alt="候船厅"></td>
  </tr>
  <tr>
    <td colspan="2"><img src="media/gameplay_ch07.jpg" alt="第七章 冰封档案局 实机画面"></td>
  </tr>
</table>

<p align="center"><sub>实机画面：第七章「冰封档案局」。倒挂的灯罩下结着一滴尖头朝上的雨。</sub></p>

---

## 下载

安装包都在 [Releases](https://github.com/Rachel-Xiang-01/-rain/releases/latest) 页面，按系统选一个：

| 平台 | 文件 | 大小 |
|---|---|---|
| **macOS**（Intel / Apple 芯片通用） | [`1.0.0-macos-universal.dmg`](https://github.com/Rachel-Xiang-01/-rain/releases/download/v1.0.0-dev/1.0.0-macos-universal.dmg) | 590 MB |
| **Windows** 64 位 | [`1.0.0-windows-x86_64.exe`](https://github.com/Rachel-Xiang-01/-rain/releases/download/v1.0.0-dev/1.0.0-windows-x86_64.exe) | 631 MB |
| **Android**（arm64） | [`1.0.0-android-arm64.apk`](https://github.com/Rachel-Xiang-01/-rain/releases/download/v1.0.0-dev/1.0.0-android-arm64.apk) | 551 MB |

## 安装

<details>
<summary><b>macOS</b></summary>

打开 dmg，把「雨向上落：未归档群岛.app」拖进 Applications。首次打开若提示「无法验证开发者」，右键点 App → 打开，或到 系统设置 → 隐私与安全性 → 仍要打开。

App 未做 Apple 公证，这个提示是正常的。

</details>

<details>
<summary><b>Windows</b></summary>

双击 exe，单文件、免安装。若出现 SmartScreen，点「更多信息」→「仍要运行」。

</details>

<details>
<summary><b>Android</b></summary>

把 apk 传到手机安装，需要允许「安装未知来源应用」。这是调试签名的侧载包，不能上架应用商店；仅支持 64 位 ARM 机型。

</details>

## 操作

| 操作 | 键 |
|---|---|
| 观察 / 拾取 / 使用 | 鼠标点击场景对象 |
| 组合两件证物 | 底部证物栏里连点两件 |
| 凝视当前场景 | `空格` |
| 手记（已得的线索） | `J` |
| 提示 | `H` |
| 返回上一间房 | `B` |

## 存档

| 平台 | 位置 |
|---|---|
| macOS | `~/Library/Application Support/Godot/app_userdata/雨向上落：未归档群岛/` |
| Windows | `%APPDATA%\Godot\app_userdata\雨向上落：未归档群岛\` |
| Android | 应用私有目录，卸载会一并删除 |

换电脑时复制目录下的 `unfiled_islands_chapter.json` 与 `unfiled_islands_campaign.json` 即可接着玩。

---

## 版本与校验

- 版本号：`1.0.0-dev`（开发版，非商店发布版）
- 打包日期：2026-11-05
- 引擎：Godot 4.7（`gl_compatibility` 渲染器）

<details>
<summary>SHA-256</summary>

```
f19a6d7224d75ad76e50a14c727a5fe7827e553ffff50b1cb255d8e025302099  雨向上落-未归档群岛-macOS-universal.dmg
dad505a280788b4e08aa7ea748b1a5748afceede7102cef8e8c9491964555acf  雨向上落-未归档群岛-Windows-x86_64.exe
d8870e2b3934af9d528476af7c8407af5c90b829c64fa01193226fe33e0641e5  雨向上落-未归档群岛-Android-arm64.apk
```

</details>

## 关于

一个小体量的私人作品，做给愿意在雨里多站一会儿的人。

**作者：rachel 和她的臭宝**　·　**仅供娱乐，请勿商用。**

<sub>本仓库只放发布信息与宣传素材，源码不公开。</sub>

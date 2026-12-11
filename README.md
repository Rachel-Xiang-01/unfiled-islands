<p align="center">
  <img src="media/logo.png" width="520" alt="雨向上落：未归档群岛">
</p>

<p align="center">
  <b>单人 · 横屏 · 第一人称点击式环境解谜</b><br>
  在十座失重的雾港小岛间取回十枚黑方块，<br>
  决定世界应该记住、使用，还是重新看见一个人。
</p>

<p align="center">
  <sub>作者：rachel 和她的臭宝</sub>
</p>

<p align="center">
  <a href="https://github.com/Rachel-Xiang-01/-rain/releases"><img src="https://img.shields.io/badge/下载-macOS%20%7C%20Windows%20%7C%20Android-1f4d6b" alt="下载"></a>
</p>

---

## 宣传片

| 片名 | 时长 | 观看 |
|---|---|---|
| 游戏宣传片 | 15 秒 | [media/trailer.mp4](media/trailer.mp4) |
| 横屏宣传短片 | 24 秒 | [media/teaser.mp4](media/teaser.mp4) |

## 下载

安装包在 [Releases](https://github.com/Rachel-Xiang-01/-rain/releases) 页面，按系统选择：

| 平台 | 文件 | 大小 |
|---|---|---|
| macOS（Intel / Apple 芯片通用） | `雨向上落-未归档群岛-macOS-universal.dmg` | 590 MB |
| Windows 64 位 | `雨向上落-未归档群岛-Windows-x86_64.exe` | 631 MB |
| Android（arm64） | `雨向上落-未归档群岛-Android-arm64.apk` | 551 MB |

## 安装

**macOS**：打开 dmg，把「雨向上落：未归档群岛.app」拖进 Applications。首次打开若提示「无法验证开发者」，右键点 App → 打开，或到 系统设置 → 隐私与安全性 → 仍要打开。App 未做 Apple 公证，这个提示是正常的。

**Windows（64 位）**：双击 exe，单文件、无需安装。若出现 SmartScreen，点「更多信息」→「仍要运行」。

**Android（arm64）**：把 apk 传到手机安装，需要允许「安装未知来源应用」。这是调试签名的侧载包，不能上架应用商店；仅支持 64 位 ARM 机型。

## 操作

鼠标点击场景对象；底部证物栏可拿起、拖用；连点两件可合成；空格凝视，`J` 手记，`H` 提示，`B` 返回上一间房。错误操作只说明依据不足，不消耗物件、也不制造死锁。

## 存档

- macOS：`~/Library/Application Support/Godot/app_userdata/雨向上落：未归档群岛/`
- Windows：`%APPDATA%\Godot\app_userdata\雨向上落：未归档群岛\`
- Android：应用私有目录，卸载会一并删除

换电脑时复制该目录下的 `unfiled_islands_chapter.json` 与 `unfiled_islands_campaign.json` 即可接着玩。

## 关于本作

十章黑方块选集，约 45 个房间，首周目 2–3 小时。每章一座岛、一件证物、一个把东西放回原处才算完成的机关；三种终局取决于你把黑方块归档、使用，还是留给下一个看见它的人。

**仅供娱乐，请勿商用。**

## 版本

- 版本号：`1.0.0-dev`（开发版，非商店发布版）
- 打包日期：2026-11-05
- 引擎：Godot 4.7（`gl_compatibility` 渲染器）
- 作者：rachel 和她的臭宝

---

<p align="center"><sub>本仓库只放发布信息与宣传素材，源码不公开。</sub></p>

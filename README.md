# Seer HP&PP Visible

《赛尔号》Unity 版的 Windows 对战记录工具。对手换下精灵后，你仍可以从阵容栏查看它最近一次的体力、技能和剩余 PP，并追溯数值来自哪一回合。

**[下载 SeerHP3.exe · v3.0.7](https://github.com/6xPp/Seer-HP-PP-Visible/releases/download/v3.0.7/SeerHP3.exe)**　·　[版本与校验文件](https://github.com/6xPp/Seer-HP-PP-Visible/releases/tag/v3.0.7)　·　[使用说明](./GUIDE.md)　·　[血量与技能 PP 获取机制](./MECHANISM.md)

## 开始记录

1. 在 Windows 上安装 [Npcap](https://npcap.com/)，将下载的 EXE 放到可写目录。使用发布版无需安装 Python。
2. 登录 Unity 版游戏，打开 SeerHP3，选择「开始监听」。如果希望把面板贴在游戏旁边，可以选择「贴合游戏」，按 Esc 分离。
3. 看到「正在接收」后再进入战斗，便于记录首发阵容。点击头像查看单只精灵，点击「全部回合」复盘。需要保存时，在下一场开始前导出 CSV。

![独立窗口中的对战记录、阵容栏和在场对手面板](./window.png)

## 如何读数

| 面板 | 示例 | 数据来源 |
| --- | --- | --- |
| 体力 | `336 / 503` | 服务器下发的当前 HP 和上限 |
| 技能 | `4/5` | 本场剩余 PP 和图鉴 PP 上限 |
| 历史值 | `~39/40` | 该技能沿用此前记录，悬停可看更新时间 |
| 用药 | `HP +150 · PP +3` | 全能恢复药剂的标称功能，实际数值以回合结算为准 |

![对方出招中的药剂功能示例](./actions.png)

如果中途开始监听，部分精灵或技能可能尚未识别。`?` 表示未知，明确的 `0` 表示数值为零。单次监听最长 60 分钟，重新连接游戏后请重新开始监听。

## 数据与隐私

程序通过 Npcap 只读接收本机游戏连接的入站消息。它不会向游戏服务器发送对战指令、注入游戏进程或修改游戏资源。贴合模式会临时调整游戏窗口的位置和大小。

名称、威力、PP 上限和药剂说明使用内置资料与 [SeerAPI](https://github.com/SeerAPI/seerapi) 查询结果。头像可从本机游戏资源或在线头像服务读取。外部查询使用资源类型和编号，原始对战消息不会随查询上传。缓存位于程序旁的 `cache` 文件夹。分享自行导出的记录前请核对内容。

## 从源码运行

使用 Windows x64、Python 3.12 和 PowerShell。在仓库根目录执行以下命令。

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe SeerBoard.py
```

生成单文件版时，让构建脚本使用同一个虚拟环境。输出位于 `dist\SeerHP3.exe`。

```powershell
.\.venv\Scripts\Activate.ps1
.\build.ps1
```

若游戏不在默认位置，可在启动前设置环境变量 `SEER_DATA_DIR` 指向游戏的 `Seer_Data` 目录。此设置用于本地头像查询。

## 源码导览

| 文件 | 负责内容 |
| --- | --- |
| [engine.py](./engine.py) | 连接选择、消息重组、战斗解析和资料查询 |
| [tracker.py](./tracker.py) | 精灵实例、回合快照、历史 PP 和 CSV |
| [SeerBoard.py](./SeerBoard.py) | 对战面板、历史回看与文件回放 |
| [dock.py](./dock.py) | 窗口贴合和分离 |
| [local_heads.py](./local_heads.py) | 只读查询本机 Unity 头像资源 |

## 参考与说明

协议字段核对参考了 [DeepSeer 的战斗消息导出模块](https://github.com/twangrbag/DeepSeer/blob/0d0c7338803132508542fa1ed95840fb91cfe3be/assistant/app/export.py#L165-L222)。静态资料来自 [SeerAPI](https://github.com/SeerAPI/seerapi)。游戏名称、角色与头像等素材的权利归各自权利人所有。

本项目为非官方工具。游戏版本变化可能导致部分记录缺失或解析失败。请遵守游戏规则，仅在获准的环境中使用。


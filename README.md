<div align="center">

# 子午线 · 星海重制版

**MERIDIAN — 一艘船，一片失联的星海，还有下一次出击。**

深空远征 · 自动交战 · 舰船整备 · 单机挂机

**[下载 Mac 版](https://github.com/Crimson227/meridian-starsea/releases/latest)**　·　[Windows 版](https://github.com/Crimson227/meridian-starsea-windows/releases/latest)　·　[反馈问题](https://github.com/Crimson227/meridian-starsea/issues)

`v1.53`　`macOS 13+`　`Apple Silicon`　`无需账号 · 离线游玩`

![子午线星海重制版实机标题画面：蓝色星球与金色星环](docs/images/title.jpg)

</div>

## 下一笔金币，花在火力还是装甲？

敌舰还剩一点血，你的主舰先撑不住了。再加一层装甲，还是抢在下一轮炮击前结束战斗？

《子午线》把这个选择放进一段深空航程：驾驶子午线号穿越失联航道，让舰炮自动交火，在每次停靠时决定怎样改装、何时再出发。打通一段航路，接到下一条信号，再看看星图上更远的地方。

![出击界面：碎星航道、敌舰情报与快速整备](docs/images/bridge.jpg)

## 舰炮会自己开火，航程由你决定

### 看一场交战，带着答案回船坞

出击前能看到敌舰的舰体、护甲与攻击，交战时能看到炮火、命中和双方剩余舰体，战后还能展开伤害详情。一次失利也能给下一次整备提供线索：火力不够、穿甲不足，还是需要多撑一轮？

![实机自动战斗：主舰与双翼侦察艇交火，显示命中伤害和双方舰体](docs/images/combat.jpg)

### 把一艘小船，慢慢改成自己的主舰

**火力、装甲、校准**是三条主要强化方向，牵动攻击、穿透、生存、出手间隔和暴击。金币有限，先补哪一项，就成了每次停靠时的小算盘。整备界面还提供主炮试射、涂装和弹道切换。

![整备界面：主舰预览、三类强化、涂装与弹道选项](docs/images/hangar.jpg)

### 星图的尽头，是第 460 关

从「外环试航」到「长夜尽头」，主线分为四段航程。普通交战、阶段关与星域首领交替出现，沿着星标一点点接通航路。想轻松巡航时，可以开启自动推进与自动强化策略；想亲自整备，可以在首领前停靠。

![舰队星图：四段主线航程，从外环试航延伸至长夜尽头](docs/images/map.jpg)

| 航程 | 关卡 | 航程 | 关卡 |
| --- | --- | --- | --- |
| 子午线航程 | 1–40 | 百关远征 | 41–100 |
| 前线远征 | 101–220 | 长夜远征 | 221–460 |

### 主线之外，还有一封迟到六年的离港申请

通过主线第 **16 关**后，登上打捞船「听潮号」，与退休船长闻秋一起返回封港的老家。**「返潮航线」包含八章、四十八关**，有自己的整备与战斗进程：从雾港来信、末班渡口，一直走到开港日。

启动演出、舰桥对话、章节故事，以及航行与首领战的不同音乐，共同串起这段旅程。

*以上图片均截自 Mac 1.53 实际运行画面。*

## 登舰之前

1. 打开 **[Mac 下载页](https://github.com/Crimson227/meridian-starsea/releases/latest)**。
2. 在 **Assets** 中下载 **`Meridian-Starsea-Mac-1.53.zip`**，解压。
3. 将 <strong>子午线 · 星海重制版.app</strong> 拖入「应用程序」，双击打开。

> 下载游戏请选上面的安装包。GitHub 自动生成的 **Source code (zip / tar.gz)** 是仓库快照，里面没有可运行的游戏。

| 项目 | 当前 Mac 版 |
| --- | --- |
| 版本 | 1.53 · 构建 58 |
| 系统 | macOS 13.0 或更新版本 |
| 芯片 | Apple Silicon（M 系列，arm64） |
| 下载大小 | 49.4 MB（49,389,380 字节） |
| 运行 | 原生 `.app`，无需账号，可离线游玩 |

## 第一次出航的小提示

- **先看战况，再买强化。** 差一点打赢时，回看双方剩余舰体和伤害详情，比盲目平均加点更有方向。
- **倍速会逐步开放。** 2× 可在前期使用；通过第 16 关解锁 4×，通过第 40 关解锁 12×。战斗倍速与待机金币的实际计时分开。
- **开自动推进时，试试「首领前停靠」。** 普通关交给舰船，关键一战前留点时间整备。
- **换设备前，带上存档。** 在「设置与存档」中导出 JSON；更新游戏或迁移设备时，用它保留航程。

<details>
<summary><strong>存档、Windows 与其他问题</strong></summary>

### 可以在 Windows 上接着玩吗？

可以下载 [Windows 1.53 版](https://github.com/Crimson227/meridian-starsea-windows/releases/latest)。核心远征进度可通过游戏内导出、导入 JSON 手动迁移；界面偏好与部分展示设置在各平台本地保存。

### 更新游戏会怎样？

更新前先在游戏内导出一份 JSON 备份，再替换应用。存档管理也支持恢复上一份备份。星海重制版使用独立存档目录，原版进度仍保留在原目录。

### Intel Mac 可以玩吗？

当前 Mac 安装包为 **arm64**，适用于 Apple Silicon Mac。

### 这里公开了什么？

本仓库提供 **Mac 游戏安装包、截图与游玩说明**。可运行的应用在 [Releases](https://github.com/Crimson227/meridian-starsea/releases) 中下载。

### 遇到问题怎么反馈？

在 [Issues](https://github.com/Crimson227/meridian-starsea/issues) 留下**系统与游戏版本、所在关卡、操作步骤和截图**，方便复现。进度相关的问题也可以附上导出的游戏存档。

</details>

<details>
<summary><strong>安装包 SHA-256 校验</strong></summary>

文件：`Meridian-Starsea-Mac-1.53.zip`

```text
5b97d64cbc66daa9a9a59cc0d255616bff685ef3ce161cce0b8ed191695eeeac
```

</details>

---

<div align="center">

**下一站，碎星航道。**

[下载 Mac 版](https://github.com/Crimson227/meridian-starsea/releases/latest) · [查看 Windows 版](https://github.com/Crimson227/meridian-starsea-windows)

</div>

# Dread Hunger (Unreal Engine 5)

欢迎来到 **Dread Hunger (Unreal Engine 5)** 发布页。本仓库提供 Windows 客户端及专用服务器的二进制下载。

---

## 下载

请前往 [Releases](https://github.com/The-Septenary-Gods/DreadHunger-UE5-Releases/releases) 页面获取最新版本。

| 发布包 | 内容 |
| --- | --- |
| Client | Windows 客户端 |
| Server | Windows 专用服务器 |

---

## 客户端

1. 解压 Client 压缩包。
2. 双击运行 `DreadHunger.exe`。
3. 进入游戏后选择任务并创建或加入远征。

---

## 专用服务器

### 基本用法

1. 解压 Server 压缩包。
2. 在终端中执行：

```bat
DreadHungerServer.exe <地图>?<参数>=<值>?<参数>=<值>... [通用参数]
```

- 第一个参数必须是地图名。
- 后续参数以 `?` 分隔，格式为 `?参数名=值`；多个参数连续使用 `?`，例：`?maxplayers=8?dayminutes=9`。
- 参数名区分大小写，参数值无需引号。
- 在客户端创建远征时，客户端会自动以 `地图?maxplayers=人数?自定义设置...` 启动服务器；手动开服时可按需传入以下参数。

### 可用地图

| 地图名（客户端默认） | 地图 | 完整地图路径 |
| --- | --- | --- |
| `Approach_Persistent` | The Approach | `/Game/Maps/NorthWestPassage/Approach/Approach_Persistent` |
| `Departure_Persistent` | The Summit | `/Game/Maps/NorthWestPassage/Departure/Departure_Persistent` |
| `Expanse_Persistent` | The Expanse | `/Game/Maps/NorthWestPassage/Expanse/Expanse_Persistent` |
| `TutorialMission` | The Isle Tutorial | `/Game/Maps/Tutorial/TutorialMission` |

> 若安装了 Mod 地图，也可使用其持久化关卡名，例如 `Archipelago_Persistent`。

### 基础参数

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `maxplayers=<整数>` | 最大玩家数 | `8` |
| `PFHRole=<角色名>` | 内部测试用：指定首个 PFH 角色名。可选 `Captain`、`Chaplain`、`Cook`、`Doctor`、`Engineer`、`Hunter`、`Marine`、`Navigator` | 无 |
| `PFHThralls=<整数>` | 内部测试用：指定 PFH 期望的 Thrall 数量 | `0` |
| `PFHInstantPreGame` | 内部测试用：存在即生效，跳过开局提示等待，立即进入预开局流程 | 不启用 |

### 自定义游戏参数

参数值均会按允许范围进行限制；未传入时使用默认值。

| 参数 | 说明 | 范围 | 默认值 |
| --- | --- | --- | --- |
| `daysbeforeblizzard=<浮点数>` | 暴风雪来临前的天数 | `2` ~ `7` | `3` |
| `dayminutes=<浮点数>` | 每天持续的分钟数 | `5` ~ `15` | `9` |
| `predatordamage=<浮点数>` | 掠食者伤害倍率 | `0.25` ~ `3` | `1` |
| `coldintensity=<浮点数>` | 寒冷强度倍率 | `0.25` ~ `3` | `1` |
| `hungerrate=<浮点数>` | 饥饿速度倍率 | `0.25` ~ `3` | `1` |
| `coalburnrate=<浮点数>` | 锅炉燃煤速度倍率 | `0.1` ~ `2` | `1` |
| `thralls=<整数>` | Thrall 数量 | `0` ~ `8` | 未指定时按约 25% 玩家比例计算（8 人约 2 名） |

### 其他参数

| 参数 | 说明 |
| --- | --- |
| `-log` | 输出日志（Unreal 通用参数） |

### 启动示例

```bat
:: The Expanse，默认 8 人
DreadHungerServer.exe Expanse_Persistent?maxplayers=8

:: 8 人，9 分钟一天，3 天后暴风雪，2 名 Thrall，并输出日志
DreadHungerServer.exe Expanse_Persistent?maxplayers=8?daysbeforeblizzard=3?dayminutes=9?predatordamage=1?coldintensity=1?hungerrate=1?coalburnrate=1?thralls=2 -log

:: 使用完整地图路径
DreadHungerServer.exe /Game/Maps/NorthWestPassage/Departure/Departure_Persistent?maxplayers=8
```

---

## 运行环境

- Windows 10 / 11 64 位
- 支持 DirectX 12 的显卡
- 建议安装最新显卡驱动

---

## 许可协议

本仓库发布的 **Dread Hunger (Unreal Engine 5)** 客户端与专用服务器二进制文件采用 **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International（CC BY-NC-ND 4.0）** 许可协议。

- 允许非商业目的下原样复制、分发和再发布
- 禁止任何商业用途
- 禁止修改、改编、转换或基于本作品创作衍生作品
- 分发或再发布时必须标注出处：The-Septenary-Gods / Dread Hunger (Unreal Engine 5)
- 必须附带许可证链接：<https://creativecommons.org/licenses/by-nc-nd/4.0/>

完整协议文本见 [LICENSE](LICENSE)。

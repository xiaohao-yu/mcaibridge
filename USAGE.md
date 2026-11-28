# 使用说明

服务地址 `http://127.0.0.1:8765`，只绑本地回环。所有请求都要带
`Authorization: Bearer <token>`，token 在 `config/mcaibridge.properties`。
所有返回都是单个 JSON，顶层有 `ok`。

## 端点

| 端点 | 作用 | 主要参数 |
|---|---|---|
| `/health` | 活没活、游戏时间 | — |
| `/v1/block` | 读一个方块 | `x y z` |
| `/v1/region` | 读一片区域 | `x1 y1 z1 x2 y2 z2`、`states=1`、`mode=palette\|list` |
| `/v1/entities` | 查实体 | `x y z r`、`type`、`limit` |
| `/v1/command` | 执行命令 | `cmd`（控制台身份，回话在 `out`） |
| `/v1/shot` | 真截图 / 离屏截图 | 见下 |
| `/v1/view` | 软件渲染器 | 见下 |
| `/v1/tex` | 查方块贴图 | `id` |
| `/verbs` | 动词表 | — |

`/v1/command` 的 `ok:true` 只代表命令被派发，是否生效看 `out` 或读回方块。

## `/v1/shot`

不带 `cx` = 玩家当前画面（等于按 F2，含 HUD）。
带 `cx cy cz` = 离屏渲染，不切相机、不闪、无 HUD。

| 参数 | 说明 |
|---|---|
| `cx cy cz` | 相机位置，`cy` 是**眼睛**高度 |
| `tx ty tz` | 看向的点（推荐，自动算朝向） |
| `yaw pitch` | 也可直接给；`tx` 存在时忽略。`pitch` 自动夹到 ±85 |
| `box` | `x1,y1,z1,x2,y2,z2`，框外不渲染（**16³ 区块段粒度**） |

分辨率固定等于窗口帧缓冲。`box` 切在实心地下会只剩黑色碎壳（地形网格的面已被剔除），
地下要看一块请用 `/v1/view`。

## `/v1/view`

自己打射线算像素，不依赖游戏渲染管线：任意分辨率、可逐方块裁剪、可脱离窗口。

| 参数 | 默认 | 说明 |
|---|---|---|
| `cx cy cz` | 0,80,0 | 相机位置（眼睛） |
| `tx ty tz` | — | 看向的点 |
| `w h` | 320×180 | 分辨率，上限 1280×720 |
| `fov` | 70 | 垂直视场角 |
| `maxdist` | 128 | 最远距离 |
| `box` | 无 | 逐方块裁剪，盒外一律不画 |
| `tex` | 0 | `1` 采样贴图，`0` 用 map color |

## 方块状态

放方块时没有单独的“朝向”参数，朝向写在方块的方括号里，属性名由方块自己决定：

```bash
/v1/command?cmd=setblock 0 64 0 minecraft:oak_stairs[facing=east,half=bottom]
/v1/command?cmd=setblock 0 64 1 minecraft:oak_log[axis=x]
/v1/command?cmd=setblock 0 64 2 minecraft:lever[face=wall,facing=south,powered=true]
/v1/command?cmd=fill 0 64 5 0 64 9 minecraft:oak_stairs[facing=east]
```

常见属性：`facing`（楼梯/门/箱子 4 向；观察者/活塞 6 向）、`axis`（原木 x/y/z）、
`face`（拉杆、按钮 floor/wall/ceiling）、`half`、`type`、`shape`、`waterlogged`。

两条硬规则：

1. **邻居派生的状态写不住**：`shape`、栅栏连接、门的 `open/powered` 会被方块更新重算。
2. **重力方块会掉**：`sand`/`gravel`/`concrete_powder` 放下就落到实心方块上。

写错会直接被命令拒绝，报错信息就够用（`没有属性"axis"`、`facing属性不能被设为"up"`）。

## 坑

| 现象 | 原因 |
|---|---|
| `401` | token 没带或不对 |
| `chunk_not_loaded` | 目标区块没加载，让玩家靠近或先 `/forceload` |
| `ok:true` 没效果 | 命令回话在 `out`；也可能世界没在 tick（看 `gametime`） |
| 截图全黑 | 相机在地下或夜里，先 `time set day` |
| `frame hook timeout` | `fabric.mod.json` 的 `mixins` 字段丢了，重装 jar |
| 俯视糊成一片 | `pitch` 超过 ±85 会让视图矩阵退化 |

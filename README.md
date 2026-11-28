# MC AI Bridge

让 AI 直接读写你的 Minecraft 世界：本地 HTTP 接口 + 不移动你相机的截图。

- Minecraft **26.3**（Fabric）
- Loader ≥ 0.20.1，Fabric API `0.167.0+26.3`，Java 25

## 安装

1. 把 `mcaibridge-0.2.0.jar` 丢进 `mods/`
2. 启动游戏，进一个存档
3. 服务只监听 `127.0.0.1:8765`，token 在 `config/mcaibridge.properties`

```bash
TOKEN=$(grep '^token=' config/mcaibridge.properties | cut -d= -f2)
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8765/health
```

## 一分钟上手

```bash
# 读一个方块（返回完整 blockstate）
curl -s -H "Authorization: Bearer $TOKEN" "http://127.0.0.1:8765/v1/block?x=0&y=64&z=0"

# 读一片区域
.../v1/region?x1=0&y1=60&z1=0&x2=15&y2=80&z2=15&states=1

# 跑命令（控制台身份，返回命令自己的回话）
.../v1/command?cmd=setblock 0 64 0 minecraft:oak_stairs[facing=east]

# 任意视角截图（不切玩家相机、不闪）
.../v1/shot?cx=0&cy=80&cz=0&tx=20&ty=64&tz=20

# 独立软件渲染器，可逐方块裁剪、任意分辨率
.../v1/view?cx=0&cy=80&cz=0&tx=20&ty=64&tz=20&w=960&h=540&tex=1
```

完整参数见 [USAGE.md](USAGE.md)。

## 限制

- `/v1/shot` 分辨率固定等于窗口帧缓冲，`box` 只有区块段（16³）粒度
- 离屏相机离玩家 200 格以上会打乱客户端区块段清单，需重启；相机留在玩家附近
- `/v1/view` 没有群系染色、水/玻璃透明、alpha 裁剪（叶子会发白）

## 许可

MIT

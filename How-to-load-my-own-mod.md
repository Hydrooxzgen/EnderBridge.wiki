# EnderBridge Mod 加载指南（Wiki）

> 本文档讲解如何在 EnderBridge 中编写并加载你自己的 Mod。
> 适用版本：EnderBridge（Python 3.13，WebSocket 8800 端口架构）

---

## 目录

1. [Mod 是什么？两种 Mod 的区别](#1-mod-是什么两种-mod-的区别)
2. [Mod 的注册方式（如何让框架加载它）](#2-mod-的注册方式如何让框架加载它)
3. [编写你的第一个客户端 Mod](#3-编写你的第一个客户端-mod)
4. [命令框架详解](#4-命令框架详解)
5. [常用 API（Utils 工具箱）](#5-常用-apiutils-工具箱)
6. [权限系统](#6-权限系统)
7. [事件系统（EventBus）](#7-事件系统eventbus)
8. [服务端 Mod 的编写](#8-服务端-mod-的编写)
9. [加载与热重载](#9-加载与热重载)
10. [常见问题与调试](#10-常见问题与调试)

---

## 1. Mod 是什么？两种 Mod 的区别

EnderBridge 的 Mod 就是一个**普通的 Python 模块**，模块内**必须导出一个名为 `Mod` 的类**（框架通过 `getattr(module, "Mod")` 获取）。

Mod 分为两种类型，在 `config.py` 的 `mods` 配置中通过不同字典区分：

| 类型 | 配置键 | 实例化时机 | 生命周期 | 典型用途 |
| --- | --- | --- | --- | --- |
| **客户端 Mod**（Client Mod） | `mods.client` | 每个 WebSocket 连接各实例化一份（`Mod(client)`） | 随连接创建/销毁 | 玩家命令、对话、位置、音乐等交互功能 |
| **服务端 Mod**（Server Mod） | `mods.server` | 启动时静态实例化一份（`Mod()`，无参） | 随进程存活 | 终端交互、全局监听、后台任务 |

### 客户端 Mod 的生命周期钩子

框架会按顺序调用（全部可选，不定义也不报错）：

- `__init__(self, client)` —— 构造，`client` 是当前连接的 `ClientConnection` 包装对象
- `onStart(self)` / `start(self)` —— 基础设施注入完成后调用（实例化后自动调用）
- `onCommand(self)` —— **返回命令映射表**（命令定义的唯一入口，见第 4 节）
- `onPocket(self, ...)` —— 处理消息包（可选，多数 Mod 用不上）
- `onDestroy(self)` / `destroy(self)` —— 连接断开或重载时清理资源

实例化时框架还会自动注入以下属性（直接用即可）：

| 属性 | 说明 |
| --- | --- |
| `self.client` | 当前连接（`ClientConnection` 包装） |
| `self.modName` | 该 Mod 在配置中的名称（键名） |
| `self.logger` | Mod 专用日志器（如 `Client:MyMod`） |
| `self.storage` | 持久化存储（`StorageManager.get_store(...)`） |
| `self.on(event, cb)` / `self.emit(event, data)` / `self.off(event)` | 事件通信 |
| `self.sapi` | SAPI 轮询句柄（可调用 `sapi.on/send` 等） |

---

## 2. Mod 的注册方式（如何让框架加载它）

打开 `config.py`（或 `config.example.py` 模板），找到 `mods` 配置：

```python
mods = {
    "client": {
        "AI": "mod.ai",
        "Tool": "mod.tool",
        "MyMod": "mod.mymod",      # <-- 在这里加你自己的客户端 Mod
    },
    "server": {
        "chat": "mod.read",
        "spam": "mod.spam",
        "AI": "mod.ai",
    },
}
```

**键名**是 Mod 的显示名称（任意字符串，建议使用大驼峰）；
**值**是模块路径，支持两种写法（框架的 `_path_to_module()` 会自动转换）：

```python
"mod.mymod"      # 点号写法（推荐）
"mod/mymod.js"   # JS 风格写法（/ 会被替换为 .，.js 后缀被移除）
```

> 把文件放在 `mod/` 目录下，例如 `mod/mymod.py`，路径就是 `"mod.mymod"`。
> 支持子目录，例如 `mod/ezmatic/main.py` → `"mod.ezmatic.main"`（参考内置的 Ezmatic Mod）。

**修改配置后需要重启 EnderBridge 才能生效**（`py -B main.py`）。
运行后日志会出现：

```
[INFO] Client Mod MyMod 已加载
```

如果加载失败，会出现 `Client Mod MyMod 加载失败`，并把详细错误输出到 `./logs/` 目录下的日志文件。

---

## 3. 编写你的第一个客户端 Mod

创建一个文件 `mod/mymod.py`，内容如下：

```python
"""我的第一个 Mod：一个简单的打招呼 + 取坐标命令"""
import asyncio

from lib.command import Command
from lib.permission import PermissionManager


class Mod:
    """我的自定义客户端 Mod"""

    # 方法表: (方法名, 参数格式, 描述, 所需权限等级)
    MY_METHODS = [
        ("hello", "<名字>", "打个招呼", 0),
        ("where", "", "查看自己坐标", 0),
        ("alert", "<内容>", "全服广播", 2),
    ]

    def __init__(self, client):
        self.client = client  # 保存连接,后续用 self.client 发送消息/执行命令

    def onCommand(self):
        """返回命令映射表:单入口命令注册在最低权限等级"""
        return {
            "normal": [
                Command.create("mymod", "我的模组（方法: hello/where/alert）")
                .add_string("方法", False)
                .add_optional_string("参数1")
                .add_optional_string("参数2")
                .add_optional_string("参数3")
                .add_optional_string("参数4")
                .add_optional_string("参数5")
                .set_func(self._cmd_mymod),
            ],
        }

    # ---- 单入口分派器(sender = 发送者玩家名) ----

    async def _cmd_mymod(self, sender, method, p1=None, p2=None, p3=None, p4=None, p5=None):
        # help 显示本模组方法列表
        if method == "help":
            lines = "\n".join(
                f"§a{Command.command_prefix}mymod {mname}{' ' + margs if margs else ''} §7- §f{mdesc}"
                for mname, margs, mdesc, _l in self.MY_METHODS
            )
            await self.client.tell(f"§eMyMod | §fHelp > §7可用方法\n{lines}", sender)
            return

        if method == "hello":
            if p1 is None:
                await self.client.tell("§c参数不足：<前缀>mymod hello <名字>", sender)
                return
            await self.client.tell(f"§e你好, §b{p1}§e!我是你的自定义 Mod~", sender)

        elif method == "where":
            pos = await self.client.getPosition(sender)
            if not pos:
                await self.client.tell("§c获取坐标失败", sender)
                return
            await self.client.tell(
                f"§a你的坐标: x={pos['x']:.1f} y={pos['y']:.1f} z={pos['z']:.1f}", sender
            )

        elif method == "alert":
            # 权限检查:需 op(2) 以上
            perm = await PermissionManager.query(sender)
            if isinstance(perm, Exception):
                await self.client.tell("§c权限查询失败", sender)
                return
            if perm < 2:
                await self.client.tell("§c权限不足", sender)
                return
            if p1 is None:
                await self.client.tell("§c参数不足：<前缀>mymod alert <内容>", sender)
                return
            await self.client.tellAll(f"§d[广播] {p1}")

        else:
            await self.client.tell(
                f"§c未知方法: {method}（输入 <前缀>mymod help 查看全部方法）", sender
            )
```

然后在 `config.py` 注册：
```python
mods = {
    "client": {
        # ... 原有 Mod ...
        "MyMod": "mod.mymod",
    },
    "server": {
        # ... 原有 Mod ...
    },
}
```

重启后，在游戏聊天框输入（默认前缀是 `!`，可在配置 `commandPrefix` 修改）：

```
!mymod hello Steve
!mymod where
!mymod alert 大家好
!mymod help
```

**内置模组都采用这种「单入口 + 方法分派」模型**：入口命令只声明字符串参数（方法 + 最多 5 个参数），方法分派与类型校验在 Mod 内部完成，每个方法可独立设置权限等级。

> 处理函数**建议写成 `async def`**；框架用 `_call_maybe_async` 兼容同步函数，但异步才能用 `await`。

---

## 4. 命令框架详解

命令由 `lib/command.py` 的 `Command` 类创建，采用**链式调用**：

```python
Command.create("命令名", "描述")          # 创建
    .add_string("参数名", True)           # 添加必选字符串参数
    .add_optional_integer("页码")         # 添加可选整数参数
    .set_func(self._cmd_xxx)              # 绑定处理函数
```

### 4.1 参数类型（链式方法）

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `add_string(desc, require)` | 字符串 | 必选/可选 |
| `add_integer(desc, require)` | 整数 | |
| `add_float(desc, require)` | 浮点数 | |
| `add_boolean(desc, require)` | 布尔值（`true/false`） | |
| `add_enum([值1, 值2], desc, require)` | 枚举（只能选列表里的值） | |
| `add_optional_xxx(desc)` | 以上类型的可选版本 | 等价于 `add_xxx(desc, True)` |
| `add(type_, desc, require)` | 自定义类型名（显示用） | 底层通用方法 |

**约束**：可选参数必须排在必选参数之后，否则抛 `ValueError`。

### 4.2 权限等级（`onCommand` 返回的键）

```python
{
    "normal": [...],  # 所有非黑名单玩家可用
    "user":   [...],  # User 等级以上（权限 >= 1）
    "op":     [...],  # OP 等级以上（权限 >= 2）
    "owner":  [...],  # 仅 Owner（权限 >= 3）
}
```

框架按等级从低到高依次尝试匹配命令，匹配失败且权限不足会提示"权限受限"。
`Blocker`（黑名单）玩家直接拒绝所有命令。

### 4.3 命令前缀与参数解析

- 前缀来自配置 `commandPrefix`（默认 `!`），可在代码中通过 `Command.set_command_prefix("~")` 动态修改（不能含空格）。
- 命令匹配规则：`msg.startswith(Command.command_prefix)` 且首词等于 `前缀 + 命令名`。
- 参数用 `Command.parse_args(input_)` 解析，**支持双引号包裹含空格参数**：

```
!mymod hello "Steve Jobs"
```
解析结果：`["Steve Jobs"]`。双引号未闭合会抛 `ValueError`。

### 4.4 命令限流

配置 `rateLimit.command` 可开启按玩家限流：

```python
rateLimit = {
    "command": {
        "enabled": False,        # 设为 True 开启
        "windowMs": 1000,        # 时间窗口（毫秒）
        "maxPerWindow": 20,      # 窗口内最多命令数
    }
}
```

超限时命令会被静默忽略，防止刷屏。

---

## 5. 常用 API（Utils 工具箱）

每个连接在握手完成后，框架会为客户端 Mod 绑定 `client`（其内部是 `ClientConnection` + `Utils`）。**你写的 Mod 里直接通过 `self.client` 调用即可**，常用方法：

### 执行游戏命令

```python
# 发命令但不关心返回
await self.client.sendCommand("say hello")

# 发命令并等待返回（默认 10 秒超时）
data = await self.client.runCommand("querytarget @s", timeout=10000)

# 严格检查:命令 > 461 字节会抛 ValueError(避免踢出房间)
await self.client.sendCommandWithCheck("gamemode creative @s")

# 不带检查直接发(可能抛错),返回 UUID
uuid = await self.client.sendCommandUnsafe("time set day")
```

### 发消息

```python
# 对单个玩家发 tellraw(需要 OP 权限)
await self.client.tell("§a你好", "Steve")            # 默认带前缀,目标可省略(=@a)
await self.client.tell("§a你好", "Steve", isPrefix=False)  # 不带前缀

# 全服广播(使用 me 命令)
await self.client.tellAll("大家好")
```

### 游戏数据查询（返回 `None` 表示失败）

```python
loc = await self.client.getLocation("@s")     # {x, y, z, dimension}
pos = await self.client.getPosition("@s")     # {x, y, z}
dim = await self.client.getDimension("@s")    # 维度名
inv = await self.client.getInventory("@s")    # 物品栏数据
me  = await self.client.getLocalPlayer()      # 本地玩家名
await self.client.closechat()                 # 关闭聊天框
```

### 订阅事件（WebSocket 事件流）

```python
def on_msg(data):
    body = data.get("body", {})
    print(body.get("message"))

# 建议传入 owner 参数(你的 modName),重载时框架会自动移除
self.client.subscribe("PlayerMessage", on_msg, owner=self.modName)
self.client.unsubscribe("PlayerMessage", owner=self.modName)
```

常用事件名：`PlayerMessage`（玩家聊天）、`BlockPlaced`（方块放置）、`ItemUsed`（使用物品）等。
（不传 `owner` 也行，但重载时容易残留订阅，建议始终传。）

### 权限查询（在命令内判断）

```python
from lib.permission import PermissionManager

level = await PermissionManager.query(sender)
# 3=owner  2=op  1=user  0=普通  <0=黑名单
if level < 2:
    await self.client.tell("§c权限不足", sender)
    return
```

### 常用模块速查

| 模块 | 内容 |
| --- | --- |
| `lib.command.Command` | 命令框架 |
| `lib.permission.PermissionManager` | 权限查询（`query(sender)`） |
| `lib.current.Current` | 全局状态（`Current.client` 主客户端、`Current.get/set` 运行时变量） |
| `lib.mods.ClientModManager / ServerModManager` | Mod 管理器 |
| `lib.utils.ClientConnection / Utils` | 连接包装 / 工具箱 |
| `lib.shared` | 共享对象（`shared.logger` 等） |

---

## 6. 权限系统

`PermissionManager.query(sender)` 返回玩家权限等级：

| 值 | 等级 | 说明 |
| --- | --- | --- |
| `3` | Owner | 最高权限（游戏内命令的主人） |
| `2` | OP | 管理员 |
| `1` | User | 普通信任玩家 |
| `0` | 普通 | 未配置 |
| `< 0` | Blocker | 黑名单，所有命令被拒绝 |

权限由 `permission.json` 配置，四个列表分别对应四个等级。

---

## 7. 事件系统（EventBus）

Mod 实例被注入 `on / emit / off`，用于 **客户端 Mod 与主客户端服务端 Mod 之间**通信：

```python
# 服务端 Mod 里广播事件
self.emit("player_joined", {"name": "Steve"})

# 客户端 Mod 里监听(注入到实例的 on)
self.on("player_joined", lambda data: print(data))
```

> 注意：`self.on`/`self.emit` 是实例注入的快捷方式，事件只在主客户端链路内传递。
> 全局事件总线 `lib.mods.event_bus` 提供 `on(event, mod_name, cb)` / `emit(event, data)` / `off(event, mod_name)`，需要跨客户端监听时使用。

---

## 8. 服务端 Mod 的编写

服务端 Mod 不绑定具体连接，**构造无参数**，用于终端交互、后台任务等。

```python
"""mod/myserver.py —— 服务端 Mod 示例"""
import asyncio

from lib.command import Command
from lib.current import Current


class Mod:
    """我的服务端 Mod"""

    def start(self):
        """框架在加载完成后调用(等价于 onStart),启动后台任务"""
        self._task = asyncio.get_running_loop().create_task(self._loop())

    async def _loop(self):
        while True:
            await asyncio.sleep(60)
            client = Current.client          # 实时取主客户端,可能为 None
            if client:
                await client.tellAll("§7[服务端] 已运行 60 秒")

    def onMessage(self, client, data):
        """收到任意 WebSocket 消息时被调用(所有服务端 Mod 都会收到)"""
        pass

    def onClientConnect(self, client, is_main_client):
        """客户端连接时回调;主客户端连接时 is_main_client=True"""
        if is_main_client:
            print("< 主客户端已连接")

    def onMainClientDisconnect(self):
        """主客户端断开时回调"""
        print("< 主客户端已断开")

    def onDestroy(self):
        """进程结束时清理"""
        if getattr(self, "_task", None):
            self._task.cancel()

    # 终端命令(通过终端输入触发,无前缀)
    commands = {
        "normal": [
            Command.create("mystatus", "查看服务端 Mod 状态")
            .set_func(lambda _: print("< MyServer 运行中")),
        ],
    }
```

注册到 `mods.server`：

```python
mods = {
    "client": { ... },
    "server": {
        "chat": "mod.read",
        "MyServer": "mod.myserver",
    },
}
```

> 服务端 Mod 也能定义 `commands` 字典（参考 `mod/read.py` 的 `chat list`、`chat reload` 等终端命令），
> 在 EnderBridge 的终端里直接输入命令名触发。

---

## 9. 加载与热重载

### 9.1 启动加载

框架启动流程：

1. 读取 `config.py` 的 `mods` 配置
2. `ServerModManager.load()` —— 加载并实例化所有服务端 Mod
3. 每个 WebSocket 连接建立后，`ClientModManager.load()` 已加载类定义，连接时 `ClientModManager(client)` 实例化所有客户端 Mod

### 9.2 游戏内热重载（客户端 Mod）

使用内置 Tool Mod 的 `tool reload` 命令（需要 **Owner** 权限）：

```
!tool reload            # 重载当前连接的全部客户端 Mod
!tool reload MyMod      # 只重载 MyMod
```

重载过程：调用旧实例的 `onDestroy` → 清除订阅/存储 → `_reimport_mod()` 绕过缓存重新导入 → 重新实例化 → 重新收集命令。

> 注意：`tool reload` 只能重载**客户端 Mod**；修改 `config.py` 新增/删除 Mod 仍需重启进程。

### 9.3 终端重载（服务端 Mod）

在 EnderBridge 终端输入（read Mod 提供的命令）：

```
read reload     # 重载所有服务端 Mod + 所有客户端 Mod 全部实例
read mod        # 列出所有服务端 Mod 与客户端 Mod
```

### 9.4 开发建议

```powershell
py -B main.py        # 用 -B 启动,避免 __pycache__ 干扰
```

改客户端 Mod 代码 → 游戏里 `!tool reload MyMod` → 立即生效，不用重启。
改服务端 Mod 代码 → 终端 `read reload` 或重启进程。

### 9.5 升级保留自定义 Mod

`python main.py update <新版本压缩包>` 升级时**只覆盖代码文件**，`mod/` 下压缩包中没有的额外文件（如你自己写的 `mod/mymod.py`、`mod/litematic/` 等自定义目录）会原样保留，`config.py` / `permission.json` 及 `resources/` 等数据也不受影响。

> 注意：若你的自定义文件与新版内置文件**同名**（如 `mod/ai.py`），会被新版覆盖；想长期保留建议改个不冲突的名字。

---

## 10. 常见问题与调试

### Q1：日志显示 "Client Mod xxx 加载失败"

可能原因：
- 路径写错：确认 `mods.client` 里的值能对应到真实文件（`mod.mymod` → `mod/mymod.py`）
- 模块里没有 `Mod` 类：框架 `getattr(module, "Mod")` 拿不到会失败
- 模块内 import 报错：`import` 了不存在的库或写错了相对导入
- 详细错误在 `./logs/` 的日志文件里（`lib.logger` 输出），先看日志

### Q2：命令输入了没反应

依次检查：
1. **前缀**：默认 `!`，你输入的是 `!mymod hello` 而不是 `mymod hello`
2. **权限**：方法表里该方法的权限等级？Owner 方法只有 owner 能用
3. **限流**：`rateLimit.command.enabled` 是否为 True？窗口内命令数是否超限
4. **参数**：必选参数是否齐全？可选参数不能排在必选参数前
5. **重载**：修改后是否执行了 `!tool reload` 或重启

### Q3：命令报 "未知的命令 xxx，权限受限"

发送者权限等级不够。用 `permission.json` 把玩家加到对应等级列表，或把命令放到更低的权限键里。

### Q4：如何看日志？

`./logs/` 目录下按日期生成日志文件，包含命令执行、Mod 加载、错误堆栈等信息。
程序控制台也会实时输出。

### Q5：服务端 Mod 里能用 `self.client` 吗？

不能直接 `self.client`（服务端 Mod 不绑定连接）。改用：
- `Current.client` —— 当前主客户端（可能为 `None`）
- `onMessage(client, data)` 回调里收到的 `client` 参数
- 需要时用 `PermissionManager` / `event_bus` 与其他部分通信

---

> 更多参考：阅读内置 Mod 的源码是最佳学习材料——
> `mod/tool.py`（命令框架范例）、`mod/read.py`（服务端 Mod 范例）、`mod/ai.py`（客户端+服务端混合范例）。

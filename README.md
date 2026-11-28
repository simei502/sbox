# sbox

自用版 sing-box 管理工具，运行在 OpenWrt 上。

不是 Open-Box 的替代品，而是一个更轻的自己做的小工具：**订阅 → 生成配置 → 跑起来**，面板用 sing-box 自带的。

## 思路

不重写内核，也不重写前端：

| 组件 | 用谁的 |
|---|---|
| 代理内核 | sing-box（现成） |
| 控制接口 | sing-box 内置 `clash_api` |
| 网页界面 | metacubexd（开源静态面板） |
| 配置生成 | 本项目的 Lua 脚本 |

所以整个项目只有几百行 Lua，就能有面板、节点切换、连接查看。

## 关键点：订阅直接给 sing-box 配置

订阅地址用 `sing-box/1.14` 这个 UA 请求时，服务器直接返回**完整的 sing-box JSON 配置**（含 48 个出站、dns、route）。

所以 sbox 不需要解析 Clash YAML，只需要：

1. 取回 JSON
2. 按本机环境改写几处（TUN 参数、端口、面板地址、日志）
3. 写入 `config.json`，交给 sing-box

## 目录

```
/opt/sbox/
├── bin/sbox            Lua 命令行
├── etc/settings.lua    设置
├── etc/sub.json        订阅缓存
├── etc/config.json     生成的配置
├── etc/cache/          fakeip 等缓存
└── ui/                 面板静态文件
```

## 命令

```sh
sbox update    # 拉取订阅
sbox gen       # 生成配置
sbox ui        # 下载/更新面板界面
sbox start     # 启动
sbox stop      # 停止
sbox restart   # 重启
sbox status    # 状态
sbox test      # 通过本地代理测连通性
sbox show      # 配置概要
```

完整路径 `/opt/sbox/bin/sbox`，可自行加软链到 `/usr/bin/sbox`。

## 设置

编辑 `/opt/sbox/etc/settings.lua`：

```lua
return {
  sub_url = "订阅地址",
  sub_ua  = "sing-box/1.14",

  clash_api = { listen = "0.0.0.0", port = 9090, secret = "sbox" },

  tun = {
    address        = "172.20.0.1/30",
    mtu            = 9000,
    interface_name = "sbox-tun",
    auto_route     = false,   -- true 才会接管系统路由
    strict_route   = false,
  },

  mixed_port = 7893,
  socks_port = 7894,
  singbox    = "/opt/open-box/bin/sing-box",
}
```

改完 `sbox gen && sbox restart`。

## 两种用法

### 1）只做本地代理（默认，最安全）

`auto_route = false`，sbox 只提供 `127.0.0.1:7893` 这个混合代理端口，不碰系统路由。

```sh
curl -x http://127.0.0.1:7893 https://api.ipify.org
```

### 2）接管局域网（要和 Open-Box 二选一）

把 `auto_route` 改成 `true`、`strict_route` 改成 `true`，重启即可。

⚠️ **同一台机器上只能有一个 sing-box 接管 TUN 路由**。如果 Open-Box 也在跑，先停掉它：

```sh
/etc/init.d/openbox stop
/etc/init.d/sbox restart
```

## 面板

浏览器打开：

```
http://<路由器IP>:9090/ui/
```

密钥在 `settings.lua` 的 `clash_api.secret`（默认 `sbox`）。

面板里能切换节点、看连接、看流量、测延迟——都由 sing-box 的 clash_api 提供。

## 开机自启

```sh
/etc/init.d/sbox enable
```

启动时会自动 `gen` 一次（若订阅缓存存在）。

## 已知限制

- 只处理「订阅已提供 sing-box 配置」的情况。如果某个订阅只给 Clash YAML，需要另做转换。
- 没有做多订阅、节点测速排序、路由可视化编辑——这些按需再加。
- 生成的配置里 `route.final` 未显式设置，未匹配的流量走第一个出站（`节点选择`）。如需固定，在 `settings.lua` 里加一项再改 `gen`。

## 依赖

| 依赖 | 说明 |
|---|---|
| `lua` | OpenWrt 自带（LuCI 依赖） |
| `luci.jsonc` | OpenWrt 自带 |
| `curl` | OpenWrt 自带 |
| `sing-box` | 复用 `/opt/open-box/bin/sing-box` |

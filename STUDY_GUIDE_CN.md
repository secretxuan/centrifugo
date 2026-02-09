# Centrifugo 学习指南

> 一个适合Go语言初学者的实时消息推送系统深度解析

## 目录

1. [项目概述](#项目概述)
2. [架构设计](#架构设计)
3. [核心模块解析](#核心模块解析)
4. [数据流转](#数据流转)
5. [学习路径](#学习路径)
6. [常见问题](#常见问题)

---

## 项目概述

### 什么是Centrifugo？

Centrifugo是一个开源的可扩展实时消息服务器。它可以向通过多种传输协议连接的在线用户即时推送消息。

**核心定位**：语言无关的 PUB/SUB 服务器

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   你的业务   │  HTTP   │  Centrifugo │  WebSocket │   客户端A   │
│   后端服务   │ ──────> │   Server    │ <─────────>  (浏览器)  │
└─────────────┘  API    └─────────────┘  Server   └─────────────┘
                            │  ▲
                            │  │ SSE / GRPC
                            │  │
                       ┌────┴──┴────┐
                       │   客户端B   │
                       │  (移动端)  │
                       └────────────┘
```

### 技术栈

| 组件 | 技术 |
|------|------|
| 语言 | Go 1.25+ |
| 核心框架 | [centrifuge](https://github.com/centrifugal/centrifuge) |
| 配置管理 | Viper |
| CLI | Cobra |
| 日志 | zerolog |
| Broker | Redis / NATS |
| 协议 | WebSocket, SSE, HTTP-streaming, GRPC, WebTransport |

---

## 架构设计

### 整体架构图

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              Centrifugo                                  │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐  │
│  │   HTTP     │    │    GRPC    │    │   Admin    │    │    WebUI   │  │
│  │  API层     │    │   API层    │    │   API层    │    │    面板    │  │
│  └─────┬──────┘    └─────┬──────┘    └─────┬──────┘    └─────┬──────┘  │
│        │                 │                 │                 │         │
│        └─────────────────┴─────────────────┴─────────────────┘         │
│                              │                                           │
│                    ┌─────────▼─────────┐                                 │
│                    │    应用层 (app)    │                                 │
│                    │  • node.go        │                                 │
│                    │  • run.go         │                                 │
│                    │  • engine.go      │                                 │
│                    └─────────┬─────────┘                                 │
│                              │                                           │
│        ┌─────────────────────┼─────────────────────┐                   │
│        │                     │                     │                   │
│  ┌─────▼──────┐      ┌──────▼──────┐      ┌──────▼──────┐             │
│  │   Client   │      │    API      │      │   Proxy     │             │
│  │  Handler   │      │  Executor   │      │   Handler   │             │
│  └─────┬──────┘      └──────┬──────┘      └──────┬──────┘             │
│        │                     │                     │                    │
│        │              ┌──────▼──────┐              │                    │
│        │              │   apiproto  │              │                    │
│        │              │  (编解码层)  │              │                    │
│        │              └──────┬──────┘              │                    │
│        │                     │                     │                    │
│  ┌─────▼─────────────────────▼─────────────────────▼──────┐            │
│  │              centrifuge.Node (核心引擎)                  │            │
│  │  • 连接管理  • 订阅管理  • 消息路由  • 历史记录           │            │
│  └─────┬──────────────────────────────────────────────┘    │            │
│        │                                                   │            │
│  ┌─────▼──────┐    ┌──────────┐    ┌──────────┐    ┌──────▼───┐      │
│  │  Transport │    │  Engine  │    │  Broker  │    │ Presence │      │
│  │  • uniws   │    │  • Memory│    │  • Redis │    │ Manager  │      │
│  │  • unisse  │    │  • Redis │    │  • NATS  │    │          │      │
│  │  • unigrpc │    │          │    │          │    │          │      │
│  └────────────┘    └──────────┘    └──────────┘    └──────────┘      │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 目录结构说明

```
centrifugo/
├── main.go                 # 程序入口
├── internal/
│   ├── app/               # 应用层 - 核心启动逻辑
│   │   ├── node.go        # Node配置构建
│   │   ├── run.go         # 主运行逻辑
│   │   ├── engine.go      # 引擎配置
│   │   └── mux.go         # HTTP路由复用器
│   │
│   ├── cli/               # 命令行工具
│   │   ├── serve.go       # serve命令
│   │   ├── gentoken.go    # 生成token工具
│   │   └── checkconfig.go # 配置检查工具
│   │
│   ├── client/            # 客户端连接处理
│   │   ├── client.go      # Client接口定义
│   │   └── handler.go     # 连接事件处理
│   │
│   ├── api/               # HTTP/GRPC API层
│   │   ├── handler.go     # HTTP API处理器
│   │   ├── grpc.go        # GRPC API处理器
│   │   ├── executor.go    # API执行器
│   │   └── consuming.go   # 消费者API
│   │
│   ├── apiproto/          # API协议编解码
│   │   ├── encode.go      # 响应编码
│   │   └── decode.go      # 请求解码
│   │
│   ├── config/            # 配置管理
│   │   ├── config.go      # 配置结构体
│   │   └── validate.go    # 配置验证
│   │
│   ├── admin/             # 管理后台API
│   │
│   ├── proxy/             # 代理功能
│   │   ├── connect.go     # 连接代理
│   │   ├── refresh.go     # 刷新代理
│   │   ├── subscribe.go   # 订阅代理
│   │   ├── publish.go     # 发布代理
│   │   └── rpc.go         # RPC代理
│   │
│   ├── transport/         # 传输层
│   │   ├── uniws/         # WebSocket传输
│   │   ├── unisse/        # SSE传输
│   │   ├── unihttpstream/ # HTTP流式传输
│   │   └── unigrpc/       # GRPC传输
│   │
│   ├── redisnatsbroker/   # Redis/NATS消息代理
│   ├── redisqueue/        # Redis队列
│   ├── consuming/         # 消费者(Kafka/SQS/PubSub)
│   └── middleware/        # 中间件
│
├── config.json            # 配置文件示例
└── docker-compose.yml     # Docker编排
```

---

## 核心模块解析

### 1. 应用启动流程 (internal/app/)

**入口点**: `main.go` -> `app.Run()`

```go
// 启动流程简化版
func Run(cmd *cobra.Command, configFile string) {
    // 1. 加载配置
    cfg, err := config.GetConfig(cmd, configFile)

    // 2. 创建Node实例 (核心引擎)
    node, err := centrifuge.New(nodeCfg)

    // 3. 配置引擎 (Memory/Redis)
    err = configureEngines(node, cfgContainer)

    // 4. 设置客户端处理器
    clientHandler := client.NewHandler(node, cfgContainer, ...)

    // 5. 设置API执行器
    apiExecutor := api.NewExecutor(node, cfgContainer, ...)

    // 6. 启动Node
    err = node.Run()

    // 7. 启动HTTP/GRPC服务器
    httpServers, err := runHTTPServers(node, cfgContainer, apiExecutor, ...)
}
```

### 2. API执行器 (internal/api/)

**支持的API端点**:

| 端点 | 功能 |
|------|------|
| `/api/publish` | 发布消息到频道 |
| `/api/broadcast` | 广播消息到所有订阅者 |
| `/api/subscribe` | 服务端订阅 |
| `/api/unsubscribe` | 服务端取消订阅 |
| `/api/presence` | 获取频道在线用户 |
| `/api/history` | 获取频道消息历史 |
| `/api/disconnect` | 断开用户连接 |
| `/api/rpc` | 远程过程调用 |

**代码示例**:
```go
// 发布消息请求
type PublishRequest struct {
    Channel string      `json:"channel"`
    Data    interface{} `json:"data"`
}

// 发布消息响应
type PublishResponse struct {
    Result struct {
        Epoch string `json:"epoch"`  // 消息时间戳
    } `json:"result"`
}
```

### 3. 客户端处理器 (internal/client/)

**处理的核心事件**:

```go
type Handler struct {
    node        *centrifuge.Node
    tokenVerifier *jwtverify.VerifierJWT
    proxyMap    *ProxyMap
}

// 客户端连接事件
func (h *Handler) OnConnect(client Client, e centrifuge.ConnectEvent) {}

// 客户端订阅事件
func (h *Handler) OnSubscribe(client Client, e centrifuge.SubscribeEvent) {}

// 客户端发布事件
func (h *Handler) OnPublish(client Client, e centrifuge.PublishEvent) {}

// RPC调用事件
func (h *Handler) OnRPC(client Client, e centrifuge.RPCEvent) {}

// 客户端断开事件
func (h *Handler) OnDisconnect(client Client, e centrifuge.DisconnectEvent) {}
```

### 4. 传输层 (internal/uniws/, internal/unisse/)

**支持的传输协议**:

| 协议 | 目录 | 特点 |
|------|------|------|
| WebSocket | `uniws/` | 双向通信，低延迟 |
| SSE | `unisse/` | 单向推送，简单 |
| HTTP-streaming | `unihttpstream/` | 单向推送，兼容性好 |
| GRPC | `unigrpc/` | 双向通信，类型安全 |
| WebTransport | `websocket/` | 新一代传输协议 |

### 5. 代理模式 (internal/proxy/)

Centrifugo支持将认证和授权委托给业务后端：

```
客户端 → Centrifugo → 你的后端API → 验证/授权 → 返回结果
         (代理请求)
```

**代理类型**:

| 代理 | 触发时机 |
|------|----------|
| Connect Proxy | 客户端连接时 |
| Refresh Proxy | 刷新连接凭证 |
| Subscribe Proxy | 客户端订阅频道时 |
| Publish Proxy | 客户端发布消息时 |
| RPC Proxy | 客户端发起RPC调用时 |

---

## 数据流转

### 消息推送流程

```
┌──────────┐     HTTP      ┌──────────┐     WebSocket    ┌──────────┐
│ 业务后端  │ ──────────>  │Centrifugo│ ──────────────>  │  客户端   │
└──────────┘   POST /api   └──────────┘                    └──────────┘
                           │
                           │ 1. 接收API请求
                           │ 2. 验证请求
                           │ 3. 查找频道订阅者
                           │ 4. 序列化消息
                           │ 5. 通过连接推送
```

### 订阅流程

```
┌──────────┐     WebSocket     ┌──────────┐      Proxy       ┌──────────┐
│  客户端   │ ───────────────>  │Centrifugo│ ──────────────>  │ 业务后端  │
└──────────┘   SUBSCRIBE msg   └──────────┘   HTTP Request   └──────────┘
                                    │                                  │
                                    │ 1. 解析订阅请求                  │
                                    │ 2. 调用Subscribe Proxy (可选)    │
                                    │ 3. 验证权限                      │
                                    │ 4. 添加到频道订阅列表             │
                                    │ 5. 返回订阅成功确认               │
```

---

## 学习路径

### 第1周：理解基础概念

**学习目标**: 理解Centrifugo的核心概念

1. **阅读官方文档**
   - [Getting Started](https://centrifugal.dev/docs/getting-started/installation)
   - [Design Overview](https://centrifugal.dev/docs/getting-started/design)

2. **运行示例**
   ```bash
   # 启动Centrifugo
   ./centrifugo --config config.json

   # 发送测试消息
   curl -X POST http://localhost:8000/api/publish \
     -H "Content-Type: application/json" \
     -H "X-API-Key: your-api-key" \
     -d '{"channel": "test", "data": {"msg": "hello"}}'
   ```

3. **理解核心概念**
   - Channel (频道)
   - Connection (连接)
   - Subscription (订阅)
   - Publication (发布)
   - Presence (在线状态)

### 第2周：代码导读

**学习目标**: 理解代码结构和启动流程

| 文件 | 作用 | 优先级 |
|------|------|--------|
| `main.go` | 程序入口 | ⭐⭐⭐ |
| `internal/app/run.go` | 主运行逻辑 | ⭐⭐⭐ |
| `internal/app/node.go` | Node配置 | ⭐⭐⭐ |
| `internal/config/config.go` | 配置结构 | ⭐⭐ |
| `internal/client/handler.go` | 客户端事件处理 | ⭐⭐⭐ |

**阅读顺序**:
1. `main.go` - 理解程序入口
2. `internal/app/cmd.go` - 理解命令结构
3. `internal/app/run.go` - 理解启动流程
4. `internal/client/handler.go` - 理解事件处理
5. `internal/api/handler.go` - 理解API处理

### 第3周：深入核心模块

**学习目标**: 理解核心引擎工作原理

1. **centrifuge库** - Centrifugo的核心依赖
   ```bash
   # 查看依赖版本
   go mod graph | grep centrifuge
   ```

2. **传输层实现**
   - `internal/uniws/` - WebSocket传输
   - 理解连接建立、消息收发、连接断开

3. **API层实现**
   - `internal/api/executor.go` - API执行逻辑
   - `internal/apiproto/` - 协议编解码

### 第4周：实战练习

**练习项目**: 构建一个实时聊天应用

```javascript
// 客户端代码示例 (使用官方SDK)
import { Centrifuge } from 'centrifuge';

const centrifuge = new Centrifuge('ws://localhost:8000/connection/websocket', {
    token: 'your-jwt-token'
});

// 订阅频道
const sub = centrifuge.newSubscription('chat:general');

// 接收消息
sub.on('publication', ctx => {
    console.log('收到消息:', ctx.data);
});

// 发布消息
sub.publish({ text: 'Hello World' });

// 连接
centrifuge.connect();
```

---

## 常见问题

### Q1: Centrifugo和直接用WebSocket有什么区别？

| 方面 | 原生WebSocket | Centrifugo |
|------|--------------|------------|
| 连接管理 | 需自己实现 | 内置 |
| 消息持久化 | 需自己实现 | 内置 |
| 离线消息 | 需自己实现 | 内置 |
| 水平扩展 | 需要Redis等 | 内置支持 |
| 认证授权 | 需自己实现 | 可配置 |

### Q2: 如何选择传输协议？

- **WebSocket**: 大多数场景的首选，双向低延迟
- **SSE**: 只需要服务端推送的场景
- **HTTP-streaming**: 兼容性要求高的场景
- **GRPC**: 需要类型安全和protobuf的场景

### Q3: 如何实现权限控制？

```go
// 方法1: JWT Token认证
cfg.Client.Token.HMACSecretKey = "your-secret-key"

// 方法2: 使用Subscribe Proxy动态授权
cfg.SubscribeProxyEndpoint = "http://your-backend/authorize-subscribe"
```

### Q4: 如何处理消息历史？

```go
// 配置消息历史
cfg.History.MaxPublicationLimit = 100
cfg.History.TTL = 300  // 消息保留时间(秒)

// 客户端恢复历史
sub.on('subscribed', ctx => {
    // 使用 recovered 获取历史消息
    ctx.data.recovered.forEach(pub => {
        console.log('历史消息:', pub);
    });
});
```

---

## 参考资源

- [官方文档](https://centrifugal.dev)
- [GitHub仓库](https://github.com/centrifugal/centrifugo)
- [Discord社区](https://discord.gg/tYgADKx)
- [Telegram群组](https://t.me/joinchat/ABFVWBE0AhkyyhREoaboXQ)

---

**学习建议**: 建议先跑通官方示例，再逐步阅读源码，最后尝试修改和扩展功能。

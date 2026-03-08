# Centrifugo 实时消息服务器 - 简历描述

## 项目简介

Centrifugo 是一个基于 Go 语言开发的高性能实时消息服务器，支持百万级并发连接和多种传输协议（WebSocket、SSE、HTTP-Stream），用于实时聊天、协作编辑、数据推送等场景。

## 项目描述（15句）

1. 基于 Go 语言和自研 centrifuge SDK 开发实时消息服务器，支持 WebSocket、SSE、HTTP-Stream 等多种传输协议，可处理百万级并发连接。

2. 设计实现 JWT 多算法认证模块，支持 HMAC/RSA/ECDSA/JWKS 签名验证，并可通过 gRPC 代理将认证逻辑委托给业务服务。

3. 开发频道订阅权限系统，支持私有频道（$前缀）、用户限制频道（#分隔符）和命名空间配置，实现灵活的多租户隔离。

4. 实现基于 Redis/NATS 的集群通信机制，通过 Survey 模式聚合集群状态，支持水平扩展和无状态部署。

5. 开发消息历史存储和恢复机制，支持 Stream/Cache 两种模式，通过 Stream Position 追踪实现断线重连后的消息恢复。

6. 设计在线状态管理模块，使用 Redis Hash 存储客户端信息，支持 Join/Leave 事件推送和用户去重统计。

7. 实现多消息队列消费者（Kafka、NATS JetStream、Redis Stream 等），通过 Dispatcher 模式统一消息分发接口。

8. 开发 HTTP/gRPC API 执行器，支持批量请求、Broadcast 多频道并发发布和幂等性发布，单次最大并发 1024。

9. 设计代理模式架构，支持 Connect、Subscribe、Publish 等多种代理类型，通过 Per-Call Data 实现跨请求状态共享。

10. 实现客户端连接并发控制机制，使用信号量限制单客户端事件处理并发数，防止资源耗尽。

11. 开发配置管理系统，支持多格式配置文件（JSON/YAML/TOML）、环境变量覆盖和热重载，使用滚动缓存优化频道选项查找。

12. 实现 Delta 增量压缩发布，减少消息传输带宽，支持通过 Idempotency Key 防止重复消息。

## 技术栈

Go、WebSocket、gRPC、Redis、NATS、Kafka、JWT、Prometheus

---

# 面试准备 - 核心问题速查

以下是最可能被问到的问题，每题准备 30-60 秒的回答。

## 必问问题

### Q1: 这个项目解决了什么问题？

实时消息推送，支持聊天、协作、数据仪表盘等场景。核心是管理大量 WebSocket 连接，实现消息的可靠分发。

### Q2: 为什么选择 Go 语言？

1. 原生协程，适合高并发
2. 内存占用低
3. 标准库网络支持完善
4. 部署简单，单一二进制

### Q3: JWT 和代理模式怎么选择？

- **JWT**：性能高，本地验证，适合静态权限
- **代理**：灵活，实时决策，适合动态权限和复杂业务逻辑

### Q4: 集群模式怎么实现的？

Redis/NATS 作为 Broker：
1. 发布者发消息到 Redis Pub/Sub
2. 所有节点订阅 Redis
3. 收到后推送给本地订阅者

### Q5: 如何保证消息不丢失？

1. 历史消息存储（Redis Stream）
2. 客户端记录 Stream Position（offset + epoch）
3. 断线重连时恢复
4. 如果 epoch 变化，说明流已重置

### Q6: 性能瓶颈在哪？

1. **连接数**：文件描述符、内存
2. **Redis 延迟**：网络 + 序列化
3. **广播**：大频道（万级订阅者）单条消息需要推送万次

### Q7: 私有频道如何实现？

1. `$` 前缀标识私有频道
2. 必须携带订阅 Token
3. Token 中 channel、sub 必须匹配

### Q8: 用户限制频道是什么？

`chat#123` 表示只有用户 123 可订阅，用于个人消息通道，无需为每个用户生成 Token。

### Q9: 幂等发布怎么实现？

发布时带 IdempotencyKey，存储层检查是否已存在，存在则返回之前的结果。

### Q10: 并发控制为什么用信号量？

1. 实现简单，一个 channel 搞定
2. 公平调度（FIFO）
3. 支持上下文取消

## 深度问题

### Q11: JWKS 是什么？为什么要支持？

动态获取公钥的机制，好处：
1. 密钥轮换无需重启
2. 多租户不同密钥
3. 集中管理降低泄露风险

### Q12: Survey 机制是什么？

节点间请求-响应，用于聚合集群状态。比如获取所有频道列表：向所有节点发请求，聚合返回结果。

### Q13: 广播和多次发布有什么区别？

Broadcast 并发向多频道发布，一次请求统一监控，独立错误处理。

### Q14: 历史消息如何清理？

1. TTL 自动过期
2. 大小限制（XTRIM）
3. 手动 API 清理

### Q15: 消息队列消费者如何设计？

Dispatcher 接口统一分发，每种队列实现独立消费者，Kafka 为每个分区创建独立消费者，用无界队列缓冲。

---

## 代码位置速查

| 模块 | 文件 |
|------|------|
| 客户端事件处理 | `internal/client/handler.go` |
| JWT 验证 | `internal/jwtverify/token_verifier_jwt.go` |
| API 执行器 | `internal/api/api.go` |
| 代理连接 | `internal/proxy/connect_handler.go` |
| Survey 机制 | `internal/survey/survey.go` |
| 消息消费 | `internal/consuming/consuming.go` |
| 配置管理 | `internal/config/container.go` |

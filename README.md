# 🌐 分布式系统实战

> 🌐 28章 实战体系

一套完整的 **分布式系统实战** 全中文实战课程体系，共 **28 章**。本课程以 HTML 可视化的形式呈现，从基础原理到工程实践循序渐进，适合系统性学习与复习。

## 🚀 快速开始

无需安装任何依赖，直接用浏览器打开 `index.html` 即可在线阅读全部章节：

```bash
open index.html   # macOS
# 或在浏览器中直接打开 index.html
```

## 📖 章节目录

| # | 章节 | 核心主题 |
|---|------|----------|
| 01 | 什么是分布式系统 | 定义与特征、集中式vs分布式、透明性原则、Fallacies of Distributed Computing |
| 02 | 系统模型与时间 | 同步/异步/部分同步模型、逻辑时钟(Lamport)、向量时钟、全局状态快照 |
| 03 | CAP定理与取舍 | CAP三选二、PACELC扩展、BASE理论、现实系统的CAP权衡 |
| 04 | 一致性模型 | 强/顺序/因果/最终一致性、线性一致性、CRDT数据结构、一致性谱系图 |
| 05 | 通信基础 | OSI七层模型、TCP/UDP对比、网络延迟与带宽、Nagle算法 |
| 06 | 序列化与编解码 | JSON/Protobuf/Thrift/Avro、Schema演化、零拷贝技术、Protobuf深度解析 |
| 07 | 分布式系统设计模式 | 服务发现、负载均衡、熔断器、重试与幂等 |
| 08 | RPC远程过程调用 | 存根/骨架、序列化、RPC vs 本地调用、gRPC实战 |
| 09 | 消息队列与事件驱动 | Pub/Sub模式、Kafka架构、消息可靠性、消费者组 |
| 10 | P2P与Gossip协议 | 对等网络、Gossip传播、SWIM故障检测、一致性哈希 |
| 11 | 服务网格 | Sidecar模式、Envoy/Istio架构、xDS协议、mTLS |
| 12 | 网络协议栈深度 | HTTP/2、QUIC、WebSocket对比、TCP拥塞控制(BBR/CUBIC) |
| 13 | 组通信与广播 | 原子广播、全序广播、Zab/Zookeeper、虚拟同步 |
| 14 | 2026通信前沿 | MRC多路径可靠连接、DMSC内容寻址、空芯光纤、CPO共封装光学 |
| 15 | 复制与一致性 | 主从/多主/无主复制、同步vs异步复制、读写延迟权衡、Quorum机制 |
| 16 | 分布式事务 | 2PC/3PC协议、TCC/Saga模式、XA事务的陷阱、最终一致性实践 |
| 17 | Raft共识算法 | Leader选举、日志复制、安全保证、成员变更 |
| 18 | Paxos与BFT | Basic/Multi-Paxos、PBFT、HotStuff、Gatling并行共识 |
| 19 | 并行计算模型 | BSP模型、超级步、A-BSP、计算-通信重叠 |
| 20 | 数据并行 | AllReduce、Ring-AllReduce、参数服务器、梯度同步 |
| 21 | 模型与流水线并行 | 张量并行、流水线并行、GPipe、1F1B调度 … |
| 22 | 分布式训练实战 | FSDP、ZeRO优化、混合精度、梯度累积 … |
| 23 | Docker与K8s编排 | 容器化原理、Pod、Service、Ingress … |
| 24 | 可观测性 | 分布式追踪(Jaeger)、指标(Prometheus)、日志(ELK)、W3C Trace Context |
| 25 | 调试与压测 | 混沌工程(Chaos Monkey)、故障注入、Jepsen测试、tc命令 |
| 26 | AI训练基础设施 | 万卡集群架构、RDMA/RoCE、NCCL集合通信、电力约束 |
| 27 | 边缘计算与IoT | 边缘-云协同、MQTT/CoAP、联邦学习、信息物理系统 |
| 28 | 综合实战项目 | 实现Raft库、构建分布式KV存储、部署多节点集群、性能分析与优化 |

## 📂 项目结构

```text
distributed-systems-tutorial/
├── index.html      # 课程主入口（在线阅读全部章节）
├── 01.html ~ 28.html   # 各章节正文
├── courses.json    # 课程元数据（标题/章节/主题）
└── theme.css       # 统一主题样式
```

## ✨ 课程特色

- **全中文实战体系**：面向中文读者，由浅入深，覆盖原理与工程实践
- **28 章完整内容**：系统化章节编排，形成完整知识闭环
- **可视化呈现**：HTML 图文并茂，适合快速浏览与重点回顾
- **即开即用**：无需构建、无需服务器，纯静态页面随开随看

---
*本课程由 `distributed-systems-tutorial/` 项目维护。*
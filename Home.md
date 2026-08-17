# Mession Wiki

Mession — 分布式 MMO 游戏服务器(C++17)。本 Wiki 记录**已实现能力**的知识(由已完成的 spec 整理而来;未实现的设计仍保留在 `Docs/superpowers/specs/`)。

## 页面

- [Async-Model](Async-Model) — C++17 异步模型(`SFutureResult` / `Async` / `AWAIT` / `TAwaitable` / `*.Async.cpp`)
- [Networking](Networking) — Actor 寻址 / MRpcChannel / 服务发现(Registry + MEndpointCache)/ ServerCall RPC 链路
- [Log](Log) — MLog 异步日志管道 / 宏用法 / 配置
- [Lua-Bridge](Lua-Bridge) — Lua 引擎集成 / 对象创建 / 各桥(log/map/reflect/rpc/vector)
- [StringUtils](StringUtils) — MFormat / MStringBuilder / MStringUtil

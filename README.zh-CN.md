[English](README.md) | 简体中文

# k8s

面向 [Lin 语言](https://github.com/linlang-dev/lin)（`>= 0.22.0`）的纯 Lin 轻量级 Kubernetes REST 与 Watch API 客户端。

## 环境要求

- Lin `>= 0.22.0`
- 纯 Lin 依赖：`grove >=0.7.0`（`features = ["http"]`）、`"lin-community/tls" = ">=0.5.0"`、`"lin-community/yaml" = ">=0.2.0"`

## 核心特性

- **纯 Lin 与 Sans-IO 核心**：kubeconfig YAML 解析、DNS-1123 / URL 校验、Watch NDJSON 流解码、`Informer` 缓存与核心资源强类型编解码均无任何 OS / 网络副作用。
- **按编译目标隔离 IO**：
  - `KubeConfig.FromInCluster` / `FromInClusterDir` 使用 `@file:When(BuildTarget.HAS_FS)` 隔离
  - `K8sClient` HTTP/TLS 层使用 `@file:When(BuildTarget.HAS_NET)` 隔离（基于 `grove.http` 与纯 Lin `tls`）
- **严格安全校验与分配前预算**：
  - 对 `namespace`、`resource`、`name` 与 `apiPath` 执行严格 DNS-1123 校验，拦截 `../`、`/`、`\`、`%`、`?`、`#` 及控制字符路径穿越。
  - 通过 `K8sLimits` 在解码 kubeconfig YAML 和 Watch NDJSON 行之前强制执行字节数与事件数量上限。
  - 拒绝重复 JSON 键、未知 Watch 事件类型、Bearer Token CRLF 注入、非字符串或非法 Base64 CA 证书，并禁用重定向以防止 Bearer Token 跨主机泄漏。
  - 强制开启自定义根 CA PEM 校验证书（`insecureSkipVerify = false`）。
- **通用资源接口**：支持 `GetResource`、`ListResources`、`CreateResource`、`PatchResource`（默认 `application/merge-patch+json`）、`PatchResourceWithType`、`DeleteResource`、`WatchResources` 与 `WatchStreamResources`。
- **Kubeconfig 客户端证书与原生 TLS 1.3 mTLS**：解码并严格校验 `client-certificate-data`、`client-key-data`、`client-certificate` 与 `client-key`（通过 `tls` / `std.crypto` 校验 X.509 与私钥 PEM，拒绝半配置/不匹配证书对及明文 `http://`），并通过 `lin-community/tls >=0.5.0` 完成 RFC 8446 TLS 1.3 双向认证。
- **流式 `WatchStream`**：按分片增量解析 NDJSON Watch 流，内置有界 `maxWatchLineBytes` 行缓冲、自动 `LastResourceVersion()` 断点续传跟踪与回调提前取消。
- **线程安全 `Informer` 缓存**：基于 `std.sync.RwLock` 的内存缓存，支持 `SyncListJson` + `ApplyWatchEvent`、有界容量 `maxItems`（`DEFAULT_INFORMER_MAX_ITEMS = 10000`）与锁外执行 `OnAdd` / `OnUpdate` / `OnDelete` 回调。
- **核心资源强类型模型**：提供 `ObjectMeta`、`ContainerSpec`、`Pod`、`Deployment`、`ServicePort`、`Service`、`ConfigMap` 与 `Secret`（含 `DecodeData`）的严格 JSON 编解码器。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/k8s" = "0.1.3"
```

## 快速开始

```lin
import k8s

fun Example(kubeconfigYaml: String) -> Unit ! k8s.K8sError {
	let cfg = try k8s.KubeConfig.ParseYaml(kubeconfigYaml)
	let client = try k8s.K8sClient.New(cfg)

	let podsJson = try client.ListResources("/api/v1", cfg.defaultNamespace, "pods", "app=web")
	let podJson = try client.GetResource("/api/v1", cfg.defaultNamespace, "pods", "web-0")
	_ = try client.PatchResource("/api/v1", cfg.defaultNamespace, "pods", "web-0", "{\"metadata\":{\"labels\":{\"env\":\"prod\"}}}")

	let events = try client.WatchResources("/api/v1", cfg.defaultNamespace, "pods", "10", 30, "")
	let nextRv = k8s.LatestResourceVersion(events.AsSlice())
	client.CloseIdleConnections()
	_ = podsJson
	_ = podJson
	_ = nextRv
	.Ok(.())
}
```

### Pod 内 In-Cluster 认证

```lin
import k8s

let cfg = try k8s.KubeConfig.FromInCluster()
let client = try k8s.K8sClient.New(cfg)
```

### 流式 Watch 与 Informer 缓存（Sans-IO）

```lin
import k8s

fun SyncAndWatch(listJson: String, ndjsonChunk: String) -> Unit ! k8s.K8sError {
	let informer = try k8s.Informer.New(k8s.InformerConfig.Default())
	informer.OnAdd((ev: k8s.InformerEvent) => {
		Println("added " + ev.key)
	})
	_ = try informer.SyncListJson(listJson)

	var stream = try k8s.WatchStream.New(k8s.K8sLimits.Default(), informer.ResourceVersion())
	_ = try stream.Feed(ndjsonChunk, (ev: k8s.WatchEvent) => {
		try informer.ApplyWatchEvent(ev)
		.Ok(true)
	})
	.Ok(.())
}
```

## 公开 API 概览

- **错误与预算**：`K8sErrorKind`、`K8sError`（`New`、`NewWithStatus`、`KindName`、`ToString`）、`K8sLimits`（`Default`、`Validate`）
- **配置加载**：`KubeConfig`（`ParseYaml`、`ParseYamlWithLimits`、`HasClientCert`、`Validate`、`FromInCluster`、`FromInClusterDir`）
- **校验与 URL 构建**：`ValidateDns1123Label`、`ValidateDns1123Subdomain`、`ValidateNamespace`、`ValidateResource`、`ValidateObjectName`、`ValidateApiPath`、`ValidateHeaderToken`、`ValidateServerUrl`、`PercentEncodeQueryValue`、`BuildResourceUrl`、`BuildListUrl`、`BuildWatchUrl`
- **Watch 与流式解析**：`WatchEventKind`（`Added`、`Modified`、`Deleted`、`Bookmark`、`Error`）、`WatchEvent`、`ParseWatchLine`、`ParseWatchNdjson`、`LatestResourceVersion`、`WatchStream`（`New`、`LastResourceVersion`、`EventsDelivered`、`IsStopped`、`Feed`、`Finish`）
- **Informer 缓存**：`InformerEventKind`（`Added`、`Updated`、`Deleted`）、`InformerEvent`、`InformerConfig`、`Informer`（`New`、`OnAdd`、`OnUpdate`、`OnDelete`、`Get`、`List`、`Len`、`ResourceVersion`、`SyncListJson`、`ApplyWatchEvent`）
- **核心资源模型**：`ObjectMeta`、`ContainerSpec`、`Pod`、`Deployment`、`ServicePort`、`Service`、`ConfigMap`、`Secret`（`DecodeData`）
- **客户端**：`K8sClient`（`New`、`GetResource`、`ListResources`、`CreateResource`、`PatchResource`、`PatchResourceWithType`、`DeleteResource`、`WatchResources`、`WatchStreamResources`、`CloseIdleConnections`）

## 历史性能基准（Historical）

以下为早期版本在 `lin 0.20.2` 上的历史实测数据（`aarch64-macos`，`samples=5`，`warmup=50ms`，`time=200ms`）：

```text
Benchmark                              Median       +/-         Mean    Throughput        B/op    allocs/op
-----------------------------------------------------------------------------------------------------------
BenchParseKubeconfig                 259.9 us     24.4%     260.9 us             -      7.8 KB           74
BenchParseWatchNdjson100               4.0 ms      5.6%       4.2 ms      3.9 MB/s    374.6 KB         2101
BenchBuildResourceUrl                  5.5 us     18.2%       6.0 us             -       164 B            4
BenchValidateDns1123                 430.8 ns     21.1%     446.7 ns             -         0 B            0
```

## 已知限制（Known Limitations）

- 强类型资源编解码覆盖核心类型（`Pod`、`Deployment`、`Service`、`ConfigMap`、`Secret`、`ObjectMeta`）；CRD 与其他资源可通过通用 JSON 接口（`GetResource`、`ListResources`、`CreateResource`、`PatchResource`、`DeleteResource`）操作。
- 支持 Bearer Token 认证、自定义根 CA PEM 校验及原生 TLS 1.3 客户端证书 mTLS；暂不含凭据自动轮换与 exec 凭据插件。
- HTTPS 传输依赖纯 Lin `tls >=0.5.0` 与 `grove >=0.7.0`（`features = ["http"]`）（TLS 1.3）。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。

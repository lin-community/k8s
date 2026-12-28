# k8s

面向 [Lin 语言](https://github.com/linlang-dev/lin)（`>= 0.20.0`）的纯 Lin 轻量级 Kubernetes REST 与 Watch API 客户端。

## 核心特性

- **纯 Lin 与 Sans-IO 核心**：kubeconfig YAML 解析、DNS-1123 / URL 校验与 Watch NDJSON 流解码均无任何 OS / 网络副作用。
- **按编译目标隔离 IO**：
  - `KubeConfig.FromInCluster` / `FromInClusterDir` 使用 `@file:When(BuildTarget.HAS_FS)` 隔离
  - `K8sClient` HTTP/TLS 层使用 `@file:When(BuildTarget.HAS_NET)` 隔离（基于 `grove.http` 与纯 Lin `tls`）
- **严格安全校验与分配前预算**：
  - 对 `namespace`、`resource`、`name` 与 `apiPath` 执行严格 DNS-1123 校验，拦截 `../`、`/`、`\`、`%`、`?`、`#` 及控制字符路径穿越。
  - 通过 `K8sLimits` 在解码 kubeconfig YAML 和 Watch NDJSON 行之前强制执行字节数与事件数量上限。
  - 拒绝重复 JSON 键、未知 Watch 事件类型、Bearer Token CRLF 注入、非字符串或非法 Base64 CA 证书，并禁用重定向以防止 Bearer Token 跨主机泄漏。
  - 强制开启自定义根 CA PEM 校验证书（`insecureSkipVerify = false`）。
- **通用资源接口**：支持 `GetResource`、`ListResources`、`CreateResource`、`PatchResource`（默认 `application/merge-patch+json`）、`PatchResourceWithType`、`DeleteResource` 与带 `resourceVersion` 续传的 `WatchResources`。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/k8s" = ">=0.1.0"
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

### 离线 Watch NDJSON 流解析

```lin
import k8s

let events = try k8s.ParseWatchNdjson(ndjsonText, k8s.K8sLimits.Default())
for ev in events {
	let kind = ev.kind.WireName()
	let rv = ev.resourceVersion
	let obj = ev.objectJson
	_ = kind
	_ = rv
	_ = obj
}
```

## 公开 API 概览

- **错误与预算**：`K8sErrorKind`、`K8sError`（`New`、`NewWithStatus`、`KindName`、`ToString`）、`K8sLimits`（`Default`、`Validate`）
- **配置加载**：`KubeConfig`（`ParseYaml`、`ParseYamlWithLimits`、`Validate`、`FromInCluster`、`FromInClusterDir`）
- **校验与 URL 构建**：`ValidateDns1123Label`、`ValidateDns1123Subdomain`、`ValidateNamespace`、`ValidateResource`、`ValidateObjectName`、`ValidateApiPath`、`ValidateHeaderToken`、`ValidateServerUrl`、`PercentEncodeQueryValue`、`BuildResourceUrl`、`BuildListUrl`、`BuildWatchUrl`
- **Watch 解析**：`WatchEventKind`（`Added`、`Modified`、`Deleted`、`Bookmark`、`Error`）、`WatchEvent`、`ParseWatchLine`、`ParseWatchNdjson`、`LatestResourceVersion`
- **客户端**：`K8sClient`（`New`、`GetResource`、`ListResources`、`CreateResource`、`PatchResource`、`PatchResourceWithType`、`DeleteResource`、`WatchResources`、`CloseIdleConnections`）

## 性能基准（Performance Baselines）

实测环境：`lin 0.20.2`（`aarch64-macos`，`samples=5`，`warmup=50ms`，`time=200ms`）：

```text
Benchmark                              Median       +/-         Mean    Throughput        B/op    allocs/op
-----------------------------------------------------------------------------------------------------------
BenchParseKubeconfig                 259.9 us     24.4%     260.9 us             -      7.8 KB           74
BenchParseWatchNdjson100               4.0 ms      5.6%       4.2 ms      3.9 MB/s    374.6 KB         2101
BenchBuildResourceUrl                  5.5 us     18.2%       6.0 us             -       164 B            4
BenchValidateDns1123                 430.8 ns     21.1%     446.7 ns             -         0 B            0
```

## 已知限制（Known Limitations）

- 采用通用 JSON 资源接口，不提供强类型 Kubernetes 资源结构体与 CRD 代码生成器。
- 当前支持 Bearer Token 认证与自定义根 CA PEM 校验；暂不支持客户端证书 mTLS 自动续期与 exec 凭据插件。
- `WatchResources` 按预算上限缓冲响应体后解析 NDJSON 事件；无限期长连接流式回调留待后续版本。
- HTTPS 传输依赖纯 Lin `tls >=0.5.0` 与 `grove >=0.7.0`（`features = ["http"]`）（TLS 1.3）。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。

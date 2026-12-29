# k8s

Pure-Lin lightweight Kubernetes REST & Watch API client built for [Lin](https://github.com/linlang-dev/lin) `>= 0.20.0`.

## Features

- **Pure-Lin & Sans-IO Core**: Kubeconfig YAML parsing, DNS-1123 / URL validation, and Watch NDJSON decoding have zero OS/network side effects.
- **Target-Gated IO Layers**:
  - `@file:When(BuildTarget.HAS_FS)` on `KubeConfig.FromInCluster` / `FromInClusterDir`
  - `@file:When(BuildTarget.HAS_NET)` on `K8sClient` (backed by `grove.http` + pure-Lin `tls`)
- **Strict Security & Pre-Allocation Limits**:
  - DNS-1123 label/subdomain validation on `namespace`, `resource`, `name`, and `apiPath` segments to block path traversal (`../`, `/`, `\`, `%`, `?`, `#`, control bytes).
  - Pre-allocation byte and event count budgets (`K8sLimits`) enforced before decoding kubeconfig YAML or Watch JSON lines.
  - Rejects duplicate JSON keys, unknown Watch event types, CRLF bearer token injection, non-string/invalid base64 CA certificates, and redirects (preventing Bearer token leaks across hosts).
  - Custom CA PEM verification enforced via `tls` with `insecureSkipVerify = false`.
- **Generic Resource API**: `GetResource`, `ListResources`, `CreateResource`, `PatchResource` (`application/merge-patch+json`), `PatchResourceWithType`, `DeleteResource`, `WatchResources`, and `WatchStreamResources`.
- **Kubeconfig Client-Certificate Parsing & Fail-Closed mTLS**: Decodes and strictly validates `client-certificate-data`, `client-key-data`, `client-certificate`, and `client-key` (X.509 + private key PEM via `tls` / `std.crypto`, rejecting half-configured pairs); `K8sClient.New` fails closed with `K8sErrorKind.Unsupported` when mTLS credentials are configured until `lin-community/tls` adds TLS 1.3 client-certificate handshakes.
- **Streaming `WatchStream`**: Incremental chunk-by-chunk NDJSON Watch parser with bounded `maxWatchLineBytes` line buffer, automatic `LastResourceVersion()` resume tracking, and callback early cancellation.
- **Thread-Safe `Informer` Cache**: `std.sync.RwLock`-backed in-memory cache supporting `SyncListJson` + `ApplyWatchEvent`, bounded `maxItems` capacity, and lock-free `OnAdd` / `OnUpdate` / `OnDelete` callbacks.
- **Typed Core Resources**: Strict JSON codecs for `ObjectMeta`, `Pod`, `Deployment`, `Service`, `ConfigMap`, and `Secret` (with `DecodeData`).

## Installation

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/k8s" = ">=0.1.0"
```

## Quick Start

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

### In-Cluster Configuration

```lin
import k8s

let cfg = try k8s.KubeConfig.FromInCluster()
let client = try k8s.K8sClient.New(cfg)
```

### Watch NDJSON Parsing (Sans-IO)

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

## Public API Overview

- **Errors & Limits**: `K8sErrorKind`, `K8sError` (`New`, `NewWithStatus`, `KindName`, `ToString`), `K8sLimits` (`Default`, `Validate`)
- **Configuration**: `KubeConfig` (`ParseYaml`, `ParseYamlWithLimits`, `Validate`, `FromInCluster`, `FromInClusterDir`)
- **Validation & URL Builders**: `ValidateDns1123Label`, `ValidateDns1123Subdomain`, `ValidateNamespace`, `ValidateResource`, `ValidateObjectName`, `ValidateApiPath`, `ValidateHeaderToken`, `ValidateServerUrl`, `PercentEncodeQueryValue`, `BuildResourceUrl`, `BuildListUrl`, `BuildWatchUrl`
- **Watch**: `WatchEventKind` (`Added`, `Modified`, `Deleted`, `Bookmark`, `Error`), `WatchEvent`, `ParseWatchLine`, `ParseWatchNdjson`, `LatestResourceVersion`
- **Client**: `K8sClient` (`New`, `GetResource`, `ListResources`, `CreateResource`, `PatchResource`, `PatchResourceWithType`, `DeleteResource`, `WatchResources`, `CloseIdleConnections`)

## Performance Baselines

Measured with `lin 0.20.2` (`aarch64-macos`, `samples=5`, `warmup=50ms`, `time=200ms`):

```text
Benchmark                              Median       +/-         Mean    Throughput        B/op    allocs/op
-----------------------------------------------------------------------------------------------------------
BenchParseKubeconfig                 259.9 us     24.4%     260.9 us             -      7.8 KB           74
BenchParseWatchNdjson100               4.0 ms      5.6%       4.2 ms      3.9 MB/s    374.6 KB         2101
BenchBuildResourceUrl                  5.5 us     18.2%       6.0 us             -       164 B            4
BenchValidateDns1123                 430.8 ns     21.1%     446.7 ns             -         0 B            0
```

## Known Limitations

- Provides a generic JSON resource interface rather than typed Kubernetes resource structs or CRD code generation.
- Supports Bearer token authentication and custom root CA PEM verification; does not include client-certificate mTLS rotation or exec credential plugins.
- `WatchResources` buffers the bounded response body and parses NDJSON events; unbounded long-lived streaming callbacks are deferred to a future release.
- Relies on pure-Lin `tls >=0.5.0` and `grove >=0.7.0` (`features = ["http"]`) for HTTPS transport (TLS 1.3).

## License

Apache-2.0 — see [LICENSE](LICENSE).

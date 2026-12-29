English | [简体中文](README.zh-CN.md)

# k8s

Pure-Lin lightweight Kubernetes REST & Watch API client built for [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`.

## Requirements

- Lin `>= 0.22.0`
- Pure-Lin dependencies: `grove >=0.7.0` (`features = ["http"]`), `"lin-community/tls" = ">=0.5.0"`, `"lin-community/yaml" = ">=0.2.0"`

## Features

- **Pure-Lin & Sans-IO Core**: Kubeconfig YAML parsing, DNS-1123 / URL validation, Watch NDJSON decoding, `Informer` cache, and typed core resource codecs have zero OS/network side effects.
- **Target-Gated IO Layers**:
  - `@file:When(BuildTarget.HAS_FS)` on `KubeConfig.FromInCluster` / `FromInClusterDir`
  - `@file:When(BuildTarget.HAS_NET)` on `K8sClient` (backed by `grove.http` + pure-Lin `tls`)
- **Strict Security & Pre-Allocation Limits**:
  - DNS-1123 label/subdomain validation on `namespace`, `resource`, `name`, and `apiPath` segments to block path traversal (`../`, `/`, `\`, `%`, `?`, `#`, control bytes).
  - Pre-allocation byte and event count budgets (`K8sLimits`) enforced before decoding kubeconfig YAML or Watch JSON lines.
  - Rejects duplicate JSON keys, unknown Watch event types, CRLF bearer token injection, non-string/invalid base64 CA certificates, and redirects (preventing Bearer token leaks across hosts).
  - Custom CA PEM verification enforced via `tls` with `insecureSkipVerify = false`.
- **Generic Resource API**: `GetResource`, `ListResources`, `CreateResource`, `PatchResource` (`application/merge-patch+json`), `PatchResourceWithType`, `DeleteResource`, `WatchResources`, and `WatchStreamResources`.
- **Kubeconfig Client-Certificate & Live TLS 1.3 mTLS**: Decodes and strictly validates `client-certificate-data`, `client-key-data`, `client-certificate`, and `client-key` (X.509 + private key PEM via `tls` / `std.crypto`, rejecting half-configured or mismatched pairs and plaintext `http://`), and authenticates over native RFC 8446 TLS 1.3 mutual TLS via `lin-community/tls >=0.5.0`.
- **Streaming `WatchStream`**: Incremental chunk-by-chunk NDJSON Watch parser with bounded `maxWatchLineBytes` line buffer, automatic `LastResourceVersion()` resume tracking, and callback early cancellation.
- **Thread-Safe `Informer` Cache**: `std.sync.RwLock`-backed in-memory cache supporting `SyncListJson` + `ApplyWatchEvent`, bounded `maxItems` capacity (`DEFAULT_INFORMER_MAX_ITEMS = 10000`), and lock-free `OnAdd` / `OnUpdate` / `OnDelete` callbacks.
- **Typed Core Resources**: Strict JSON codecs for `ObjectMeta`, `ContainerSpec`, `Pod`, `Deployment`, `ServicePort`, `Service`, `ConfigMap`, and `Secret` (with `DecodeData`).

## Installation

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/k8s" = "0.1.3"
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

### Streaming Watch & Informer Cache (Sans-IO)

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

## Public API Overview

- **Errors & Limits**: `K8sErrorKind`, `K8sError` (`New`, `NewWithStatus`, `KindName`, `ToString`), `K8sLimits` (`Default`, `Validate`)
- **Configuration**: `KubeConfig` (`ParseYaml`, `ParseYamlWithLimits`, `HasClientCert`, `Validate`, `FromInCluster`, `FromInClusterDir`)
- **Validation & URL Builders**: `ValidateDns1123Label`, `ValidateDns1123Subdomain`, `ValidateNamespace`, `ValidateResource`, `ValidateObjectName`, `ValidateApiPath`, `ValidateHeaderToken`, `ValidateServerUrl`, `PercentEncodeQueryValue`, `BuildResourceUrl`, `BuildListUrl`, `BuildWatchUrl`
- **Watch & Streaming**: `WatchEventKind` (`Added`, `Modified`, `Deleted`, `Bookmark`, `Error`), `WatchEvent`, `ParseWatchLine`, `ParseWatchNdjson`, `LatestResourceVersion`, `WatchStream` (`New`, `LastResourceVersion`, `EventsDelivered`, `IsStopped`, `Feed`, `Finish`)
- **Informer Cache**: `InformerEventKind` (`Added`, `Updated`, `Deleted`), `InformerEvent`, `InformerConfig`, `Informer` (`New`, `OnAdd`, `OnUpdate`, `OnDelete`, `Get`, `List`, `Len`, `ResourceVersion`, `SyncListJson`, `ApplyWatchEvent`)
- **Typed Core Resources**: `ObjectMeta`, `ContainerSpec`, `Pod`, `Deployment`, `ServicePort`, `Service`, `ConfigMap`, `Secret` (`DecodeData`)
- **Client**: `K8sClient` (`New`, `GetResource`, `ListResources`, `CreateResource`, `PatchResource`, `PatchResourceWithType`, `DeleteResource`, `WatchResources`, `WatchStreamResources`, `CloseIdleConnections`)

## Performance Baselines (Historical)

Historical baseline measured on `lin 0.20.2` (`aarch64-macos`, `samples=5`, `warmup=50ms`, `time=200ms`):

```text
Benchmark                              Median       +/-         Mean    Throughput        B/op    allocs/op
-----------------------------------------------------------------------------------------------------------
BenchParseKubeconfig                 259.9 us     24.4%     260.9 us             -      7.8 KB           74
BenchParseWatchNdjson100               4.0 ms      5.6%       4.2 ms      3.9 MB/s    374.6 KB         2101
BenchBuildResourceUrl                  5.5 us     18.2%       6.0 us             -       164 B            4
BenchValidateDns1123                 430.8 ns     21.1%     446.7 ns             -         0 B            0
```

## Known Limitations

- Typed resource codecs cover core types (`Pod`, `Deployment`, `Service`, `ConfigMap`, `Secret`, `ObjectMeta`); CRDs and other resources use the generic JSON API (`GetResource`, `ListResources`, `CreateResource`, `PatchResource`, `DeleteResource`).
- Supports Bearer token authentication, custom root CA PEM verification, and native TLS 1.3 client-certificate mTLS; does not include automatic credential rotation or exec credential plugins.
- HTTPS transport relies on pure-Lin `tls >=0.5.0` and `grove >=0.7.0` (`features = ["http"]`) with TLS 1.3.

## License

Apache-2.0 — see [LICENSE](LICENSE).

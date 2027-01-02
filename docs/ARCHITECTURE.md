# Architecture — `k8s` (`0.1.7`)

Pure-Lin lightweight Kubernetes REST & Watch API client (`lin >= 0.22.0`, Apache-2.0, zero FFI, zero `unsafe`).

## 1. Layered Module DAG (`src/`)

```text
Layer 3 (Target-Gated I/O — HAS_NET / HAS_FS):
  src/client.lin           K8sClient (REST CRUD, Patch, Watch, WatchStream, TLS 1.3 + mTLS) [HAS_NET]
  src/incluster.lin        KubeConfig.FromInCluster / FromInClusterDir                     [HAS_FS]
          │
Layer 2 (Sans-IO Streaming, Caching & Resource Models):
  src/informer.lin         Thread-safe Informer cache (std.sync.RwLock, OnAdd/OnUpdate/OnDelete)
  src/watch_stream.lin     Incremental NDJSON WatchStream with bounded line buffer & RV tracking
  src/watch.lin            WatchEventKind, WatchEvent, ParseWatchLine, ParseWatchNdjson
  src/watch_scan.lin       Fast NDJSON line framing scanner
  src/watch_json_scan.lin  Zero-copy Watch event JSON field scanner
  src/resources.lin        Typed core models: ObjectMeta, Pod, Deployment, Service, ConfigMap, Secret
  src/kubeconfig.lin       KubeConfig YAML parser, CA & client-cert/key PEM validation
          │
Layer 1 (Security Validation & Errors):
  src/validation.lin       DNS-1123 label/subdomain, apiPath, server URL, header & query encoding
  src/errors.lin           K8sErrorKind, K8sError, K8sLimits
```

External pure-Lin dependencies (`lin.toml`):
- `grove >=0.7.0` (`features = ["http"]`) for HTTP client transport
- `lin-community/tls >=0.5.0` for verified RFC 8446 TLS 1.3 and client-certificate mutual TLS
- `lin-community/yaml >=0.2.0` for kubeconfig YAML parsing

## 2. Core Contracts & Invariants

1. **Strict Target Isolation**:
   - All kubeconfig parsing, DNS-1123 validation, Watch NDJSON decoding, `Informer` caching, and typed core resource codecs are pure Sans-IO.
   - Filesystem reads are isolated in `src/incluster.lin` (`@file:When(BuildTarget.HAS_FS)`); network transport is isolated in `src/client.lin` (`@file:When(BuildTarget.HAS_NET)`).
2. **Fail-Closed Security & Anti-Traversal**:
   - `ValidateNamespace`, `ValidateResource`, `ValidateObjectName`, and `ValidateApiPath` strictly enforce DNS-1123 grammar to block `../`, `/`, `\`, `%`, `?`, `#`, and control bytes.
   - Rejects duplicate JSON keys, unknown Watch event types, CRLF bearer token injection, mismatched/half-configured client-cert pairs, client-cert over plaintext `http://`, and HTTP redirects (preventing Bearer token leakage across hosts).
   - Root CA PEM verification enforces `insecureSkipVerify = false`.
3. **Pre-Allocation Budgets (`K8sLimits`)**:
   - Limits on kubeconfig YAML size, Watch line bytes (`maxWatchLineBytes`), event counts, and `Informer` capacity (`DEFAULT_INFORMER_MAX_ITEMS = 10000`) are checked prior to allocation.
4. **Lock-Safe `Informer` Callbacks**:
   - `Informer` guards its in-memory store with `std.sync.RwLock` and invokes `OnAdd`, `OnUpdate`, and `OnDelete` callbacks outside the write lock to prevent re-entrant deadlocks.

## 3. Failure & Degradation Behavior

| Failure Mode | Contract & Error Surface |
| :--- | :--- |
| Invalid DNS-1123 segment, traversal token, or CRLF header | Rejected locally prior to HTTP send (`K8sErrorKind.InvalidInput`) |
| Oversized kubeconfig, Watch line, or `Informer` item cap exceeded | Fails closed before allocation (`K8sErrorKind.LimitExceeded`) |
| Mismatched client cert/key PEM or mTLS over `http://` | Rejected during `KubeConfig.Validate` (`K8sErrorKind.InvalidConfig` / `Tls`) |
| HTTP redirect on authenticated request | Rejected immediately to prevent Bearer token exfiltration |
| Watch stream callback returns `.Ok(false)` | Clean early cancellation (`IsStopped() == true`), preserving `LastResourceVersion()` |

## 4. Non-Goals & Known Boundaries

- Typed resource codecs cover core resources (`ObjectMeta`, `ContainerSpec`, `Pod`, `Deployment`, `ServicePort`, `Service`, `ConfigMap`, `Secret`); CRDs and other Kubernetes groups use the generic JSON resource API (`GetResource`/`ListResources`/`CreateResource`/`PatchResource`/`DeleteResource`).
- Supports Bearer tokens, custom root CA PEM, and native TLS 1.3 mTLS; does not include automatic credential rotation or `exec` credential plugins.
- HTTPS transport relies on pure-Lin `tls >=0.5.0` (TLS 1.3).

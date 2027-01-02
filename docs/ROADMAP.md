# Roadmap — `k8s`

Target ecosystem tier: **Tier 2 Cloud-Native Control-Plane Client** (Pure-Lin Kubernetes REST, WatchStream & Informer).

## Maturity Tiers & Exit Criteria

| Stage | Target Grade | Exit Criteria |
| :--- | :---: | :--- |
| **Stage 1 (Current `0.1.7`)** | **A** | Pure-Lin kubeconfig YAML + in-cluster auth, TLS 1.3 root CA & mTLS client cert, DNS-1123 anti-traversal validation, generic CRUD/Patch, streaming `WatchStream`, `RwLock`-backed `Informer`, typed core resources, 8.25x Watch NDJSON fast path, clean `lin fmt --check`, `lin check --deny-warnings --include-tests`, `lin test --no-cache` (`def`, `--opt speed`, `--race`), `lin semver-check`, and Tier 2 docs suite. |
| **Stage 2 (`0.2.x` Controller Helpers)** | **A+** | List-Watch reflector loop with `410 Gone` automatic resync, Server-Side Apply (`application/apply-patch+yaml` / JSON), subresource helpers (`status`, `scale`, `logs`), and live Kind/k3s integration test matrix. |
| **Stage 3 (`0.3.x` Production)** | **S** | Projected service-account token hot-reload (periodic in-cluster token refresh), Lease-based leader election (`coordination.k8s.io/v1`), CRD typed codec builder helpers, and sustained multi-hour Watch reconnect soak on Linux. |

## Prerequisites & Upstream Dependencies

- `lin-community/grove >=0.7.0` (`features = ["http"]`)
- `lin-community/tls >=0.5.0` (RFC 8446 TLS 1.3 + mTLS)
- `lin-community/yaml >=0.2.0` (kubeconfig parsing)

## Tracked Work Items

1. **Reflector & `410 Gone` Resync**: Combine `ListResources` + `WatchStreamResources` + `Informer` with automatic bookmark tracking and backoff resync when `resourceVersion` expires.
2. **Projected Token Refresh**: Re-read `/var/run/secrets/kubernetes.io/serviceaccount/token` on TTL/401 for long-running in-cluster workloads.
3. **Subresources & Server-Side Apply**: First-class helpers for `/status`, `/scale`, pod log streaming, and field-manager Server-Side Apply patches.
4. **Live Cluster Interop**: Integration test suite against real Kubernetes API server (`kind` / `k3s`) verifying mTLS, Watch bookmarks, and Informer reconciliation.

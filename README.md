# Zero-Downtime Releases & End-to-End Observability on AKS

A hands-on DevOps project evolving **Google Online Boutique** on **Azure AKS** from default Kubernetes deployments to **zero-downtime releases**, **Canary deployments**, and **end-to-end request tracing**, continuously tested under simulated user traffic with **Grafana k6**.

---

## Project Roadmap

| Phase | Branch | Focus | Why Move to the Next Phase |
| :--- | :--- | :--- | :--- |
| **Phase 1** | `phase-1-default-rolling-update` | Default K8s `RollingUpdate` + k6 load test | Dropped live user requests during pod termination. |
| **Phase 2.a** | `phase-2a-native-zero-downtime` | `preStop`, `PDB`, right-sized requests, **Envoy Gateway** | Achieved `0.00%` failed requests, **but** buggy code passing `/healthz` still rolls out to 100% of users. |
| **Phase 2.b** | `phase-2b-argo-rollouts-canary` | **Argo Rollouts** + Envoy traffic splitting + Helm | Limits blast radius (`10% -> 50% -> 100%`), **but** still lacks deep request tracing and auto-rollbacks. |
| **Phase 3** | `phase-3-e2e-observability` | **OpenTelemetry + Prometheus + Grafana Tempo** | Traces every HTTP request across layers and auto-rolls back on error/latency spikes. |

---

## Phase 1: Default Kubernetes Rolling Update (Baseline)

### What We Built
* Deployed Online Boutique (`release/ak-k8s-manifests.yaml`) on AKS (`Standard_B2s_v2`, 1–3 nodes) using default Kubernetes settings (`replicas: 1`, L4 `LoadBalancer` service `frontend-external`, no `preStop`, no `PDB`).
* Ran **Grafana k6** from Docker outside the cluster (`10` Virtual Users hitting the app continuously at ~30 req/s) while triggering `kubectl rollout restart deployment/frontend`.

### Problem Faced
Kubernetes reported `deployment "frontend" successfully rolled out`, **but k6 caught 8 failed requests (`0.61%`)** inside a 2-second window:
* `connection refused` — Traffic hit the old pod IP right after the app stopped listening.
* `no route to host` — Traffic reached the node right after the pod's network interface was removed.

**Root Cause:** Kubernetes sends `SIGTERM` to stop the container immediately, while `kube-proxy` takes 1–3 seconds to remove the pod's IP from Service routing.

---

## Phase 2.a: Native Zero-Downtime, FinOps Right-Sizing & Envoy Gateway

### 1. Zero-Downtime Config Added
Updated `release/ak-k8s-manifests.yaml` for all 10 stateless microservices:
* **`replicas: 2`** on the 4 core traffic-path services (`frontend`, `productcatalogservice`, `currencyservice`, `cartservice`).
* **`maxUnavailable: 0` & `maxSurge: 1`** so a new pod becomes `Ready` before an old pod terminates.
* **`preStop: sleep 10` + `terminationGracePeriodSeconds: 30`** so old pods stay alive for 10 seconds to finish in-flight requests while Kubernetes updates routing rules.
* **`PodDisruptionBudget` (`minAvailable: 1`)** on the 4 core services to protect against AKS node upgrades and drains.

### 2. What We Observed Under k6 Load (5 Endpoints)
* All `connection refused` and `no route to host` errors disappeared.
* **1 error remained (`0.07%` — `1 / 1,273`):** `Post ".../cart/empty": EOF`.
* **Why:** `frontend-external` is a **Layer-4 LoadBalancer**. Because k6 reuses open TCP connections (HTTP Keep-Alive), traffic pinned to one `frontend` pod (visible in `kubectl top pods`, where one pod used `20m` CPU and the other sat at `1m`). When the 10s `preStop` ended, that pinned socket snapped shut.

### 3. Cost & Scaling Issue: 3 Nodes Used at Only 7–12% CPU
After setting `replicas: 2` on the 4 core services, AKS scaled up to **3 nodes**, even though `kubectl top nodes` showed actual usage was tiny (`7%–12%` CPU, `13%–25%` memory).

* **Why this happened:** The Kubernetes scheduler and Cluster Autoscaler make decisions based on **CPU/Memory Requests** in your YAML — *not* actual usage. Online Boutique's default `100m–200m` CPU requests pushed Node 2 to **98% CPU Requested**, forcing AKS to spin up extra nodes.
* **Important Rule:** **Do NOT remove `requests` and `limits` completely.** Without requests, pods lose QoS protection and Horizontal Pod Autoscaler (HPA) breaks. Without memory limits, one leaking container can crash the whole node.

#### How We Resolved It
1. Measured actual per-pod usage under active k6 traffic:
   ```bash
   kubectl top pods --sort-by=cpu
   ```
2. Updated **only `resources.requests`** (CPU & memory) to match real usage plus ~35–50% headroom.
3. Kept **`resources.limits` unchanged** (production best practice: right-size requests for accurate bin-packing/cost, keep memory limits for OOM safety, and allow CPU headroom to burst without throttling).
4. **Result:** Node CPU request pressure dropped sharply, allowing all pods to consolidate back onto **1 node** instead of 3.

### 4. Architecture Note: SSR vs. SPA in Browser DevTools
Online Boutique's `frontend` is a **Server-Side Rendered (SSR) Go application**, not a Single Page Application (like standard React/Angular).
* **How browser inspection changes:** HTML and CSS are rendered on the `frontend` server first and sent to the browser. All calls to `productcatalogservice`, `currencyservice`, and `cartservice` happen **server-to-server over gRPC inside AKS** — so you will not see those backend API calls in Chrome DevTools' Network tab.
* **Next.js comparison:** Next.js SSR / Server Components follow the exact same model (server renders HTML and fetches backend data internally before responding to the browser).

### 5. Switching to Envoy Gateway (Layer-7)
To fix L4 Keep-Alive pinning and prepare for Canary traffic splitting:
* Installed **Envoy Gateway** and configured a `GatewayClass`, `Gateway`, and `HTTPRoute` pointing to `frontend`.
* Removed the old L4 `frontend-external` LoadBalancer service.
* Re-ran `kubectl rollout restart deployment/frontend` under continuous k6 load (5 endpoints, ~35 req/s).

#### Why Envoy Gateway Eliminated the Final `0.07%` `EOF` Error
* **L4 (`kube-proxy`) limitation:** Routes *new TCP connections* only. HTTP Keep-Alive kept a k6 socket pinned to the terminating `frontend` pod until `SIGTERM` snapped it shut at second 10 (`EOF`).
* **L7 (Envoy Gateway) fix:** Terminates client Keep-Alive at the gateway, routes **each individual HTTP request** across healthy pods, and immediately removes `Terminating` pods via Kubernetes `EndpointSlice` updates while in-flight requests drain during `preStop`.

#### How All 5 Controls Work Together for Zero Downtime
1. **`replicas: 2` + `PDB` (`minAvailable: 1`):** Keeps at least 1 pod alive 24/7, even during AKS node upgrades/drains.
2. **`maxUnavailable: 0` + `maxSurge: 1`:** Starts and health-checks the new pod *before* terminating an old pod.
3. **Envoy Gateway (L7):** Prevents Keep-Alive pinning, stops routing to `Terminating` endpoints immediately, and powers exact L7 canary traffic splitting.
4. **`preStop: sleep 10`:** Gives Envoy and K8s networking time to drain routing while active requests finish.
5. **`terminationGracePeriodSeconds: 30`:** Hard deadline before `SIGKILL` if a container hangs.

---

## Final Results Comparison (Phase 1 vs. Phase 2.a)

| Stage | Setup | Failed Requests | P95 Latency | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | Default `RollingUpdate`, `replicas: 1`, L4 Service | `0.61%` (`8 / 1,297`) ❌ | `111.25ms` | `connection refused` & `no route to host` |
| **Phase 2.a (L4)** | `replicas: 2`, `preStop: 10s`, `PDB`, L4 Service | `0.07%` (`1 / 1,273`) ❌ | `269.17ms` | Fixed network race; 1 `EOF` from Keep-Alive pinning |
| **Phase 2.a (Envoy L7)** | Right-sized requests + **Envoy Gateway** (`HTTPRoute`) | **`0.00%`** (`0 / 1,617`) ✅ | `348.82ms` | **True zero-downtime release achieved** |

---

## Next Step: Phase 2.b (Argo Rollouts Canary)
Even with `0.00%` dropped connections, native `RollingUpdate` still pushes broken code (that passes basic `/healthz` checks) to 100% of users. In **Phase 2.b**, we connect **Argo Rollouts** to our Envoy `HTTPRoute` to shift traffic gradually (`10% -> 25% -> 50% -> 100%`) and safely abort bad releases.
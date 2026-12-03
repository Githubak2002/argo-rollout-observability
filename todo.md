1. envoy-gateway-system → Envoy Gateway Controller 
- Watches for Kubernetes Gateway API resources (GatewayClass, Gateway, HTTPRoute).
- Why there's no LoadBalancer/Proxy pod yet: This pod does not handle user traffic itself. Once you apply a Gateway manifest, this controller will automatically spin up the actual Envoy Proxy data-plane pods and an Azure LoadBalancer service.

2. argo-rollouts → Argo Rollouts Controller
- Watches for Rollout and AnalysisTemplate custom resources across your cluster. When you deploy a Rollout in the app namespace, this controller manages the stable/canary ReplicaSets, updates HTTPRoute traffic weights (via the Gateway API plugin), and handles promotions or rollbacks.
- service/argo-rollouts-metrics (8090/TCP): Exposes Prometheus metrics for rollout health and status.
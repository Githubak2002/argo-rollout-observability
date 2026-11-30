#### Install Envoy Gateway via Helm

helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.10.0 \
  -n envoy-gateway-system \
  --create-namespace

#### Create the GatewayClass and Gateway
kubectl apply -f envoy-gtw/gateway.yaml

#### get gtw
kubectl get gateway 

#### Route Traffic to Online Boutique's Internal frontend Service

kubectl apply -f envoy-gtw/httproute.yaml

#### List the http route
kubectl get httproute
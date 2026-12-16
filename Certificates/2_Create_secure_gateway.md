## Create secure Gateway

### Create namespace for Gateway

```bash
kubectl create namespace signed-gateway

```

### Create secret for Gateway

```bash
kubectl create secret tls signed-gateway-tls --namespace signed-gateway \
  --key=./tls.key \
  --cert=./tls.crt

```

### Check Secret

```bash
kubectl get secrets --namespace signed-gateway

kubectl get secret --namespace signed-gateway signed-gateway-tls -o yaml

```

### Create signed Gateway

```bash

kubectl apply --namespace signed-gateway -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: signed-gateway
spec:
  gatewayClassName: maingatewayclass
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    allowedRoutes:
      namespaces:
        from: All
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        group: ""
        name: signed-gateway-tls
EOF

```

### Raw test

```bash
nodeip=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')

openssl s_client -connect "$nodeip:32548" \
  -servername "$domain" </dev/null

```
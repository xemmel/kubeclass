## Kubernetes Course
### 2026-12-14


Morten la cour
lacour@gmail.com

## Rollout restart

```bash
kubectl rollout restart deployment webapi

```

## Maintanance

```bash
kubectl cordon multicluster-worker2



kubectl uncordon multicluster-worker2


kubectl drain multicluster-worker2 --ignore-daemonsets


kubectl get nodes

```

## User certificates

```bash
User

   - Create private key
   - Signing Request (CN=morten,O=developers)


openssl req -new -key "./cert/developer.key" \
  -out "./cert/developer.csr" \
  -subj "/CN=morten/O=developers"

## CSR to cp
multipass transfer devserver:/tmp/developer.csr .
multipass transfer .\developer.csr control-plane-flowgrait-k8s:/tmp/developer.csr

## ca.crt to dev
multipass transfer control-plane-flowgrait-k8s:/etc/kubernetes/pki/ca.crt .
multipass transfer .\ca.crt devserver:/tmp/ca.crt


## crt to dev
multipass transfer control-plane-flowgrait-k8s:/tmp/developer.crt .
multipass transfer .\developer.crt devserver:/tmp/developer.crt



BASEREQUEST=$(cat /tmp/developer.csr | base64 | tr -d '\n')

kubectl apply -f - <<EOF
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: user-csr
spec: 
  request: $BASEREQUEST
  signerName: kubernetes.io/kube-apiserver-client
  usages:
    - client auth
EOF


1) Register a cluster


kubectl config set-cluster "company-cluster" \
  --server="$CLUSTER_BASE_ADDRESS" \
  --certificate-authority=./cert/ca.crt \
  --embed-certs=true

kubectl config set-credentials currentuser \
   --client-certificate=./cert/developer.crt \
   --client-key ./cert/developer.key \
   --embed-certs=true


kubectl config set-context company-currentuser \
  --cluster="company-cluster" \
  --user=currentuser

kubectl config use-context company


## Create a Role with full access in namespace devsandbox

kubectl create role developer-full-access --verb=* --resource=* --namespace devsandbox

kubectl create rolebinding developer-full-access-developers \
  --role=developer-full-access --group=developers --namespace devsandbox


kubectl create clusterrole namespace-lister \
  --verb=list \
  --resource=namespace

kubectl create clusterrolebinding namespace-lister-developers \
   --clusterrole namespace-lister \
   --group=developers 

kubectl auth can-i list namespaces \
  --as developer \
  --as-group developers

kubectl auth can-i list pods \
  -n devsandbox \
  --as developer \
  --as-group developers

  ```

  ## Pull Secrets

  ```bash
  kubectl create secret generic test-secret --from-literal=thesecret=verysecretkey

kubectl create secret docker-registry azure-secret \
  --docker-server teknologisk.azurecr.io \
  --docker-username teknologisk \
  --docker-password 5qPA...

      spec: 
      containers: 
        - name: webapi-container
          image: teknologisk.azurecr.io/mywebapi:3.0
      imagePullSecrets:
        - name: azure-secret

```


### Debug Pod

```bash

kubectl create namespace debug
kubectl run --namespace debug debug --image nginx


kubectl exec -it --namespace debug debug -- bash


```


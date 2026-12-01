##
(Flask) with vulnerabilities, работающее с PostgreSQL.
**CI (Continuous Integration):** GitHub Actions. 
**CD (Continuous Deployment):** Fluxcd (GitOps).
**Управление секретами:** HashiCorp Vault 
**Оркестратор:** Kubernetes (Minikube).
**Сеть:** Cilium (CNI).

##
	**Start project**

	**Install Flux**

flux bootstrap github \
  --owner=0honeyheart0 \
  --repository=my-ci-project \
  --branch=main \
  --path=./clusters/my-cluster \
  --personal \
  --token-auth

	**Install Helm**
  
helm install vault hashicorp/vault --namespace vault --create-namespace \
  --set "server.ha.enabled=true" \
  --set "server.ha.raft.enabled=true" \
  --set "server.ha.replicas=1"

	**Initializing Vault**
kubectl exec -ti vault-0 -n vault -- vault operator init

	**Get 3/5 keys**
kubectl exec -ti vault-0 -n vault -- vault operator unseal <**KEY**>

	**K8s auth on**
kubectl exec -ti vault-0 -n vault -- vault auth enable kubernetes
kubectl exec -ti vault-0 -n vault -- vault write auth/kubernetes/config \
    kubernetes_host="https://kubernetes.default.svc"
    
    

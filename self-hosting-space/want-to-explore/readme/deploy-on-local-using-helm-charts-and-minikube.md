---
description: >-
  A step-by-step guide to deploying Hyperswitch locally using Helm and Minikube,
  with setup, access, cleanup, and troubleshooting instructions.
icon: kubernetes
metaLinks:
  alternates:
    - deploy-on-local-using-helm-charts-and-minikube.md
---

# Deploy on Local using Helm Charts and Minikube

### **One-click setup**

Copy and paste the below in your terminal. The script will check for missing prerequisites (kubectl, helm, curl, jq) and install any that are missing, spin up a local Kubernetes cluster, deploy Hyperswitch, configure a merchant account and business profile, add 4 dummy connectors (stripe\_test, paypal\_test, fauxpay, pretendpay), set up routing rules, and seed 50 test transactions across all connectors

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/juspay/hyperswitch/refs/heads/main/scripts/hyperswitch-explore.sh)
```

Or review the deployment guide given below.

### **Part 1: Setting Up a Local Kubernetes Cluster with Minikube/OrbStack**

### Option 1: Setting Up a Local Kubernetes Cluster with Minikube

#### **Step 1: Install Required Tools** <a href="#id-5nsuvyw3aien" id="id-5nsuvyw3aien"></a>

**a. kubectl**

kubectl is the CLI for interacting with Kubernetes clusters.\
To install it, refer to the official guide:[ Install kubectl](https://kubernetes.io/docs/tasks/tools/)

**b. Minikube**

Minikube is a local Kubernetes cluster for development/testing.\
Install Minikube following the official documentation:[ Install Minikube](https://minikube.sigs.k8s.io/docs/start/)

**c. Helm**

Helm is a package manager for Kubernetes applications.\
Install Helm using the instructions here:[ Install Helm](https://helm.sh/docs/intro/install/)

#### **Step 2: Start Minikube** <a href="#v4ghhsu6urci" id="v4ghhsu6urci"></a>

Start a Minikube cluster with sufficient resources:

```bash
minikube start --cpus=4 --memory=7900 --driver=docker
```

You can also use `--driver=virtualbox` or `--driver=hyperkit` depending on your system.

Verify the cluster is running:

```bash
kubectl get nodes
```

### Option 2: Setting Up a Local Kubernetes Cluster using OrbStack (Only for macOS)

**Step 1: Install Required Tools**

```bash
brew install helm
brew install --cask orbstack
```

`orbstack` is a macOS app, so it needs `--cask`. OrbStack includes `kubectl`, so you don't need to install it separately.

{% hint style="info" %}
If you don't have administrator rights, install the app into your home folder instead:\
`HOMEBREW_NO_SUDO=1 brew install --cask --appdir="$HOME/Applications" orbstack`
{% endhint %}

**Step 2: Set Up Kubernetes in OrbStack**

1. Open the OrbStack application.
2. Navigate to the Pods section.
3. Enable Kubernetes from the settings.
4. Make sure OrbStack has enough resources. Like the Minikube option above, give it at least 4 CPUs and 8 GB of memory (OrbStack settings > System).
5. Check that `kubectl` talks to OrbStack:

```bash
kubectl config use-context orbstack
kubectl get nodes
```

### **Part 2: Deploy Hyperswitch on Kubernetes Using Helm** <a href="#jqgk5qw5bkgo" id="jqgk5qw5bkgo"></a>

#### **Step 1: Add and Update the Hyperswitch Helm Repository** <a href="#id-75zpwj4wb8db" id="id-75zpwj4wb8db"></a>

```bash
helm repo add hyperswitch https://juspay.github.io/hyperswitch-helm
helm repo update
```

#### **Step 2: Install Hyperswitch** <a href="#id-4ckek6lepkr2" id="id-4ckek6lepkr2"></a>

Install the Helm chart and create the namespace:

```
helm install hypers-v1 hyperswitch/hyperswitch-stack -n hyperswitch --create-namespace
```

The first install pulls many images and takes a few minutes. Check the status of the pods and wait until all of them show `Running` and are ready (`READY` is `1/1`, or `n/n`):

```bash
kubectl get pods -n hyperswitch
```

{% hint style="success" %}
That's it! Hyperswitch should be up and running on your local cluster🎉 🎉
{% endhint %}

#### **Step 3: Accessing Services** <a href="#id-6pkposi9l5fl" id="id-6pkposi9l5fl"></a>

The services aren't reachable from your machine until you forward their ports. Run these commands (they keep running in the background):

```bash
kubectl port-forward service/hypers-v1-hyperswitch-server 8080:80 -n hyperswitch > /dev/null 2>&1 &
kubectl port-forward service/hyperswitch-control-center 9000:80 -n hyperswitch > /dev/null 2>&1 &
kubectl port-forward service/hyperswitch-web 9050:9050 -n hyperswitch > /dev/null 2>&1 &
kubectl port-forward service/hypers-v1-grafana 3000:80 -n hyperswitch > /dev/null 2>&1 &
kubectl port-forward service/hypers-v1-vector 3103:3103 -n hyperswitch > /dev/null 2>&1 &
kubectl port-forward service/mailhog 8025:8025 -n hyperswitch > /dev/null 2>&1 &
```

Access services at:

* App server:[ http://localhost:8080](http://localhost:8080/) (check [http://localhost:8080/health](http://localhost:8080/health): it should answer `health is good`)
* Control center:[ http://localhost:9000](http://localhost:9000/)
* Hyperswitch Web:[ http://localhost:9050/HyperLoader.js](http://localhost:9050/HyperLoader.js)
* Grafana:[ http://localhost:3000](http://localhost:3000/) (redirects to the login page)
* Vector:[ http://localhost:3103](http://localhost:3103/) (an API endpoint, so opening it in a browser shows an error page)
* Mailhog:[ http://localhost:8025](http://localhost:8025/)

{% hint style="info" %}
The Unified Connector Service (UCS) is turned off by default, so there is nothing to forward for it. If you enable it with `--set hyperswitch-app.hyperswitch-ucs.enabled=true`, also run `kubectl port-forward service/hyperswitch-ucs 8000:8000 -n hyperswitch > /dev/null 2>&1 &` to reach it at [http://localhost:8000](http://localhost:8000/).
{% endhint %}

Once Hyperswitch is running, [test a payment](https://docs.hyperswitch.io/self-hosting/want-to-explore/account-setup/test-a-payment).

### **Cleanup** <a href="#id-13mcbknndl2h" id="id-13mcbknndl2h"></a>

To uninstall Hyperswitch and clean up the namespace:

```bash
pkill -f "kubectl port-forward"   # stop the port-forwards from Step 3
helm uninstall hypers-v1 -n hyperswitch
kubectl delete namespace hyperswitch
```

The chart also installs Prometheus Operator CRDs, which are cluster-wide, so deleting the namespace doesn't remove them. If nothing else in your cluster uses Prometheus Operator, remove them as well:

```bash
kubectl get crd -o name | grep monitoring.coreos.com | xargs kubectl delete
```

### **Troubleshooting** <a href="#ywgi5rvuean2" id="ywgi5rvuean2"></a>

#### **View Pod Logs** <a href="#id-7wtmzixwrfeq" id="id-7wtmzixwrfeq"></a>

```bash
kubectl logs <pod-name> -n hyperswitch
```

#### **View Events** <a href="#ptykemgnnwf0" id="ptykemgnnwf0"></a>

```bash
kubectl get events -n hyperswitch --sort-by='.metadata.creationTimestamp'
```
